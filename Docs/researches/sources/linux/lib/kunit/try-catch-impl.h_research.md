# Research: sources/linux/lib/kunit/try-catch-impl.h

## Purpose
This internal header provides the inline initializer for KUnit try/catch state shared between implementation and tests.

## Important APIs/Data Structures
- `kunit_try_catch_init()` assigns the owning `struct kunit`, try callback, catch callback, and timeout into `struct kunit_try_catch`.
- It uses `kunit_try_catch_func_t` from the public KUnit try/catch header.
- The file forward-declares `struct kunit` and guards itself with `_KUNIT_TRY_CATCH_IMPL_H`.

## Control Flow
- There is no standalone runtime flow beyond field assignment in the inline initializer.
- Callers initialize a try/catch object, then pass it to `kunit_try_catch_run()` from `try-catch.c`.

## Dependencies
- Includes `<kunit/try-catch.h>` and `<linux/types.h>`.
- Depends on the public structure layout of `struct kunit_try_catch`.

## Integration Points
- Used by `try-catch.c`, `test.c`, and KUnit self-tests that need direct setup of try/catch objects.
- Provides a small internal API boundary between public declarations and implementation-specific initialization.

## Risks
- Because it is inline, any structure layout change requires all users to rebuild.
- It performs no validation; invalid callbacks or timeout values fail later when running the try/catch.
- Internal headers included from tests can expose implementation details that tests may overfit to.

## Test/Build Signals
- Build signal: files including this header compile after any try/catch structure changes.
- Runtime signal: KUnit try/catch tests initialize objects correctly and observe expected try/catch dispatch.
