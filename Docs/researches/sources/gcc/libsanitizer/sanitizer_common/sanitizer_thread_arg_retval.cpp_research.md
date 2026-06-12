# Research: sources/gcc/libsanitizer/sanitizer_common/sanitizer_thread_arg_retval.cpp

## Purpose
This file implements thread argument and return-value tracking used primarily for leak checking. It keeps thread start arguments and join results alive until detach or join semantics say they are no longer reachable.

## Important APIs/Data Structures
- `ThreadArgRetval::Data`: per-thread record containing `Args`, generation number, detached flag, and completion state.
- `CreateLocked`, `GetArgs`, `Finish`, `BeforeJoin`, `AfterJoin`, `DetachLocked`, and `GetAllPtrsLocked`.
- `DenseMap<uptr, Data> data_`: thread-id keyed storage.

## Control Flow
- `CreateLocked` initializes the per-thread record, stores the detached state and initial argument pointer, and advances a wrapping generation counter used to detect thread-id reuse.
- `GetArgs` returns the original start routine and argument only while the thread has not completed.
- `Finish` marks joinable threads as done and swaps `arg_retval` from the original argument pointer to the thread return value; detached finished threads are erased immediately.
- `BeforeJoin` validates that the target is known and joinable, returns its generation token, and calls `Die()` if `detect_invalid_join` is enabled and the join is invalid.
- `AfterJoin` erases the record only if the thread still exists and the generation token matches, preventing stale joins from deleting reused thread ids.
- `GetAllPtrsLocked` collects every currently tracked argument or return-value pointer for leak scanning.

## Dependencies
- `sanitizer_thread_arg_retval.h` for the class definition.
- `sanitizer_placement_new.h` only indirectly through included infrastructure.
- Common runtime flags such as `detect_invalid_join`.

## Integration Points
- Intended to be wrapped around `pthread_create`, `pthread_detach`, and `pthread_join`-like interceptors using the templated helper methods declared in the header.
- Provides leak detectors with a precise list of pointers that should still be considered live due to threading semantics.

## Risks
- If cancellation or fork interactions are not handled, pointers can remain artificially live or be dropped incorrectly; the header comments call both areas out as missing support.
- Generation wraparound is handled, but only by skipping the sentinel `kInvalidGen`; extreme reuse still depends on joins happening promptly enough to avoid ambiguity.

## Test/Build Signals
- The explicit detached-vs-joinable split and generation-based reuse defense are strong behavioral signals to test.
- Error reporting for invalid joins routes through `Die()`, so integration tests can validate both permissive and fatal join modes.
