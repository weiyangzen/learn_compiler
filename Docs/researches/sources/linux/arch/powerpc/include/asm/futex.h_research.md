# Research: sources/linux/arch/powerpc/include/asm/futex.h

## Purpose
Implements PowerPC futex atomic primitives for userspace words. The header provides the architecture's in-user atomic arithmetic and compare-exchange operations.

## Important APIs/Data Structures
- `__futex_atomic_op(...)` is the inline assembly template for read-modify-write loops.
- `arch_futex_atomic_op_inuser()` handles `FUTEX_OP_*` arithmetic and logic updates.
- `futex_atomic_cmpxchg_inatomic()` performs an in-atomic compare-exchange against userspace.

## Control Flow
- Both paths start with `masked_user_access_begin()` and end with `user_access_end()`.
- The assembly uses `lwarx/stwcx.` retry loops to update the word atomically.
- Exception-table fixups map access faults to `-EFAULT`, and unsupported futex ops return `-ENOSYS`.

## Dependencies
- Relies on `asm/synch.h` for PPC atomic barrier snippets.
- Uses generic futex op codes, uaccess helpers, and PowerPC exception-table macros.

## Integration Points
- The generic futex core calls these hooks for `FUTEX_WAKE_OP`, compare-and-swap, and related userspace synchronization operations.

## Risks
- The interface assumes aligned 32-bit futex words.
- A barrier or fixup mistake would create rare memory-ordering or fault-handling bugs under contention.
- Because it targets userspace memory directly, bad address handling is security-sensitive.

## Test/Build Signals
- Build coverage comes from PPC futex support in generic locking code.
- Runtime issues surface under heavy pthread/futex contention, wake-op use, or fault-injection against invalid user pointers.
