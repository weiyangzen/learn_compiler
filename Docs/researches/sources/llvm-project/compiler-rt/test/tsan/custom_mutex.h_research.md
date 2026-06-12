# Research: sources/llvm-project/compiler-rt/test/tsan/custom_mutex.h

## Purpose
validates custom mutex annotations and user-defined synchronization modeling in `custom_mutex.h`.

## Important APIs/Data Structures
- Declared/defined symbols: `Mutex`, `Lock`, `TryLock`, `Unlock`, `Wait`, `Broadcast`, `LockImpl`, `TryLockImpl`, `UnlockImpl`, `Prof`.
- Shared/static state includes `std::atomic<bool> locked_`, `int seq_`, `static int prof_data_`, `int Mutex::prof_data_`.
- Important runtime APIs exercised: `__tsan`, `signal`, `std::atomic`.
- Uses TSan interface entry points directly, so names and argument semantics are part of the test contract.

## Control Flow
Key execution symbols are `Mutex`, `Lock`, `TryLock`, `Unlock`, `Wait`, `Broadcast`, `LockImpl`, `TryLockImpl`, `UnlockImpl`, `Prof`. The core path is built around calls to `__tsan`, `signal`, `std::atomic`.

## Dependencies
- local include(s): `test.h`
- system/library include(s): `atomic`, `vector`, `sanitizer/tsan_interface.h`
- ThreadSanitizer public interface hooks

## Integration Points
- Integration is through the compiler-rt TSan lit suite: the source is compiled with TSan instrumentation and observed through process output/exit status.

## Risks
- Timing-dependent scheduling may make the test sensitive to slow or overloaded bots.

## Test/Build Signals
- This file has no explicit lit directives in its own body; its signal comes from consumers or the surrounding lit configuration.
