# Research: sources/gcc/libsanitizer/sanitizer_common/sanitizer_termination.cpp

## Purpose
This file implements the common sanitizer termination path: registering death callbacks, executing them in the right order, handling fatal `CHECK` failures, and selecting between `abort()` and `_exit()` based on runtime flags.

## Important APIs/Data Structures
- `AddDieCallback` / `RemoveDieCallback`: manage a small internal callback stack.
- `SetUserDieCallback`: installs the externally visible death callback.
- `Die()`: central no-return termination routine.
- `SetCheckUnwindCallback`: optional hook invoked before a fatal `CHECK` terminates.
- `CheckFailed(...)`: formatted fatal assertion handler.
- `InternalDieCallbacks` and `UserDieCallback`: global callback state.

## Control Flow
- `AddDieCallback` fills the first free slot in a fixed array of five internal callbacks.
- `RemoveDieCallback` compacts the callback array with `internal_memmove` so later callbacks remain packed.
- `Die()` invokes the user callback first, then internal callbacks in reverse order, then either `Abort()` or `internal__exit(exitcode)` depending on `common_flags()->abort_on_error`.
- `CheckFailed` prints a standardized failure line including the current thread id, then uses an atomic `first_tid` guard so only one thread performs the full fatal path while others trap or sleep briefly if a failure is already in progress.
- The exported C API `__sanitizer_set_death_callback` simply forwards to `SetUserDieCallback`.

## Dependencies
- `sanitizer_common.h` for reporting, atomics, thread ids, traps, and runtime flags.
- `sanitizer_libc.h` for `internal_memmove`.

## Integration Points
- Used indirectly by almost every sanitizer subsystem that terminates via `Die()` or `CHECK`.
- The reporting code in `sanitizer_symbolizer_report.cpp` ends fatal signal handling through `Die()`.
- External consumers can register callbacks through the public `__sanitizer_set_death_callback` symbol.

## Risks
- The internal callback storage is fixed at five entries; additional registrations fail silently via a `false` return rather than dynamic growth.
- `CheckFailed` assumes nested failures are unrecoverable and traps quickly, which is correct for robustness but can complicate debugging.
- Callback execution order matters: user callback first, internal callbacks last-in-first-out.

## Test/Build Signals
- The fixed callback array and exported death-callback API are easy targets for focused unit or integration tests.
- The atomic first-thread logic around `CheckFailed` is a strong concurrency-safety signal for catastrophic paths.
