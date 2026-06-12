# Research: sources/linux/arch/alpha/include/asm/futex.h

## Purpose
This header implements Alpha futex atomic operations on user memory, including atomic arithmetic/logical updates and compare-exchange used by the generic futex core.

## Important APIs/data structures
- `__futex_atomic_op(...)`: inline assembly macro embedding LL/SC update logic plus exception-table fixups.
- `arch_futex_atomic_op_inuser(...)`: supports `FUTEX_OP_SET`, `ADD`, `OR`, `ANDN`, and `XOR` against a user `u32`.
- `futex_atomic_cmpxchg_inatomic(...)`: compare-exchange on user memory with in-atomic fault handling.
- Uses `EXC(...)` fixup annotations, `access_ok`, and `__ASM_SMP_MB`.

## Control flow
Both public helpers first validate the user pointer with `access_ok()`. `arch_futex_atomic_op_inuser()` switches on the futex opcode and expands the appropriate LL/SC inline assembly update sequence; on success it stores the observed old value into `*oval`. `futex_atomic_cmpxchg_inatomic()` performs a guarded LL/SC compare/store loop, exits early when the old value mismatches, and uses exception-table entries to translate user faults into error returns instead of fatal exceptions.

## Dependencies
- `linux/futex.h`, `linux/uaccess.h`, `asm/errno.h`, `asm/barrier.h`.
- Exception-table machinery from `asm/extable.h` via `EXC(...)` macros defined elsewhere in the Alpha uaccess path.

## Integration points
- Implements the architecture hooks consumed by the generic futex subsystem.
- Ties together Alpha barriers, user-access checking, and exception-table fault recovery.

## Risks
- User-memory LL/SC sequences are subtle; wrong fixup metadata would turn recoverable page faults into crashes or stale state.
- Only a subset of futex ops is supported directly; unsupported ops return `-ENOSYS`.

## Test/build signals
- Build signal is successful futex core compilation on Alpha.
- Runtime signals include correct pthread/futex behavior under contention and proper `-EFAULT` handling for bad user addresses.
