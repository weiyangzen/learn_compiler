# Research: sources/linux/include/uapi/linux/futex.h

## Purpose
This header defines futex syscall operation numbers, futex2 wait flags, vector wait structures, robust-list ABI structures, PI/owner bits, bitset constants, and wake-op encoding helpers.

## Important APIs/Data Structures
Important constants include `FUTEX_WAIT`, `FUTEX_WAKE`, requeue, wake-op, PI lock/unlock/trylock, bitset operations, `FUTEX_PRIVATE_FLAG`, `FUTEX_CLOCK_REALTIME`, futex2 size/NUMA/private flags, `FUTEX_WAITV_MAX`, `FUTEX_WAITERS`, `FUTEX_OWNER_DIED`, and `FUTEX_TID_MASK`. Key structs are `futex_waitv`, `robust_list`, and `robust_list_head`. `FUTEX_OP()` encodes atomic wake-op commands and comparisons.

## Control Flow
Userspace performs atomic memory operations around futex syscalls. The kernel waits, wakes, requeues, manages PI state, or walks robust lists at thread exit based on the operation and user memory word contents.

## Dependencies
It includes `linux/compiler.h` for `__user` annotations and `linux/types.h` for fixed-width types.

## Integration Points
It integrates with libc pthread mutex/condvar implementations, language runtimes, robust mutex recovery, priority-inheritance locking, and vectorized wait syscalls.

## Risks
Futex correctness depends on exact userspace atomic protocols and memory ordering outside this header. Robust-list structs are explicitly ABI-fixed. Incorrect owner bits or circular robust lists can deadlock or require kernel safeguards.

## Test/Build Signals
Signals include futex selftests, pthread robust/PI mutex tests, waitv tests, timeout clock tests, and ABI layout checks across architectures.
