# Research: sources/gcc/libstdc++-v3/include/tr1/stdlib.h

## Purpose
This TR1 wrapper exposes `cstdlib` facilities under the TR1 `<stdlib.h>` spelling and conditionally re-exports selected TR1 functions into the header namespace.

## Important APIs/data structures
- Header guard `_GLIBCXX_TR1_STDLIB_H`.
- Includes `bits/requires_hosted.h` and `tr1/cstdlib`.
- Under `_GLIBCXX_HOSTED` and `_GLIBCXX_USE_C99_STDLIB`, re-exports `atoll`, `strtoll`, `strtoull`, `abs`, and conditionally `div`.

## Control flow
- All logic is compile-time gated.
- If hosted and C99 stdlib support are enabled, the header adds `using std::tr1::...` declarations; otherwise it only forwards to `tr1/cstdlib`.

## Dependencies
- `bits/requires_hosted.h`
- `tr1/cstdlib`
- Feature macros `_GLIBCXX_HOSTED`, `_GLIBCXX_USE_C99_STDLIB`, and `_GLIBCXX_USE_C99_LONG_LONG_DYNAMIC`

## Integration points
- Provides TR1 header compatibility while selectively exposing C99 additions based on platform configuration.
- Bridges the implementation namespace `std::tr1` into the header’s expected surface.

## Risks
- Exported names differ by feature macros, so API surface is configuration-dependent.
- `div` exposure is suppressed for dynamic long-long configurations, which can surprise code expecting a uniform interface.

## Test/build signals
- Compilation should cover both the base forwarding path and macro-enabled `using` declarations.
- The thin wrapper structure means most behavioral validation belongs to `tr1/cstdlib` and consumers.
