# Research: sources/gcc/libitm/config/linux/futex.h

## Purpose
Declares the internal futex wait/wake APIs used by libitm’s Linux synchronization code. It is a narrow header whose role is to keep the raw syscall details out of higher-level lock code.

## Important APIs/Data Structures
Declares `futex_wait(std::atomic<int> *addr, int val)` and `futex_wake(std::atomic<int> *addr, int count)`. It includes `local_atomic` so the interface consistently uses `std::atomic<int>`.

## Control Flow
The header itself has no control flow; it only defines the interface. Callers typically store a specific marker value into an atomic word and then call these functions to block or wake based on that word.

## Dependencies
Depends on the local atomic abstraction and the implementation in `config/linux/futex.cc`. It is directly included by `config/linux/rwlock.cc`.

## Integration Points
Acts as the boundary between the lock implementation and the lower-level futex syscall wrappers. Any Linux libitm build that uses the futex-based `gtm_rwlock` passes through this interface.

## Risks
The API is intentionally tiny, so the main risk is semantic rather than structural: callers must pair the futex word protocol correctly with memory ordering. Misuse usually deadlocks rather than producing obvious compile failures.

## Test/Build Signals
Compilation is trivial; correctness is demonstrated indirectly by `gtm_rwlock` contention tests. Missing or mismatched atomic types would be caught at compile time.
