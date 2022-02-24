Suggestions from the TypeScript and Rust communities on Reddit.

## Do not expose both snake_case and camelCase API
From TorbenKoehn
> Why do you add snake_case and camelCase versions of each method? It's completely unneeded and just increases bloat and in some cases probably even memory footprint. There's no reason why you would keep the snake_case versions just because it comes from Rust. JS doesn't use snake_case style anywhere in the standard libraries

I dispute any relevant memory footprint, but the more I think about this the more I think that Torben is right. Having two APIs exported by default is both more bloated and will make this harder to maintain. But... there is part of me that much prefers the snake_case names. I am still deciding what to do.

## Move OptionExit to Symbol
From Asha200
> This [const OptionExit = Object.freeze(new GuardedOptionExit());] looks like the perfect use-case for a Symbol.

Using a singleton class instance in this way was a way of keeping the guarded function implementations as similar as possible. But because of how it's constructed, they do end up being different and so perhaps a Symbol would make more sense.

## Utility function to safely run a block and return a Result
From u/TMiguelT
> I wonder if you could make a utility function that runs a given block of code in a try/catch, and therefore converts it to a Result. Then you could interop better with exception-throwing functions.

Cool idea. The biggest problem is how to determine the correct Result type. Should it be a `string` or `Error`? What if the thrown value is neither - should we convert to an Error? With that aside, I like the idea and it would expand on the Guarded functions implementation too. The implementation for Option is basically the same

```ts
Result.safe = <T, A extends any[]>(
   fn: (...args: A) => T,
   ...args: A
): Result<T, Error> => {
   try {
      return Ok(fn(...args));
   } catch (err) {
      if (err instanceof Error) {
         return Err(err);
      } else {
         return Err(new Error(String(err)));
      }
   }
};

Option.safe = <T, A extends any[]>(
   fn: (...args: A) => T,
   ...args: A
): Option<T> => {
   try {
      return Some(fn(...args));
   } catch {
      return None;
   }
}
```

## Unwrap method on Result<T, E> to throw contained E
From u/OdderG
> Can you add a kind of unwrap function that when called on Err, it will throw the contained Error instead of Failed to unwrap Result (found Err)?

This idea is interesting, but the issue is that we would want the function to behave differently depending on the contained type. `Result<_, string>` should `throw new Error(<string>)`, but we'd probably prefer `Result<_, Error>` to `throw <Error>`. This leads to questions about other `E` types and what we want to throw in each case. My gut feeling is that this is bloat, but I also think it's something I would end up using if it were there. So a couple of ideas:

### Concept

Method has special handling cases for `string` and `Error` types:

```ts
...
   unwrap_or_err(): T {
      if (this[IsOk]) {
         return this.val;
      } else if (typeof this.val === "string") {
         throw new Error(this.val);
      } else if (this.val instanceof Error) {
         throw this.val;
      } else {
         this.unwrap();
      }
   }
...
```

### Locking `E` type

Same as the first implementation, but with additional type-detail at the interface level which attempts to prevent use on anything other than `string` or `Error` types:

```ts
...
   unwrap_or_err: E extends string | Error ? () => T : never;
...
```