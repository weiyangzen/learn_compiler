# Research: sources/llvm-project/compiler-rt/lib/safestack/safestack_util.h

## Purpose
Supplies small SafeStack utility primitives without pulling in sanitizer_common runtime dependencies.

## Important APIs/Data Structures
Defines `SFS_CHECK`, `RoundUpTo`, `IsAligned`, and RAII class `MutexLock` for `pthread_mutex_t`.

## Control Flow
`SFS_CHECK` prints a failure message and aborts. `RoundUpTo` validates power-of-two boundary and rounds sizes upward. `MutexLock` locks in the constructor and unlocks in the destructor.

## Dependencies
Depends only on pthread, stdio, and stdlib headers.

## Integration Points
Used by `safestack.cpp` and `safestack_platform.h` for assertion checks, alignment calculations, and interceptor initialization locking.

## Risks
`RoundUpTo` does not explicitly check arithmetic overflow. `MutexLock` is non-copy-protected only implicitly through private pointer state; accidental copying would be unsafe, though current code uses it as a local temporary. `SFS_CHECK` aborts immediately and is unsuitable for recoverable errors.

## Test/Build Signals
SafeStack builds validate the header. Runtime tests that hit allocation/setup paths indirectly exercise alignment checks and mutex locking.

