# Research: sources/linux/arch/x86/include/asm/futex.h

## Purpose
Implements the x86 in-user-memory futex atomic operations and cmpxchg helpers using inline assembly plus exception-table fixups for fault-safe access.

## Important APIs/Data Structures
- Important macros/constants: `_ASM_X86_FUTEX_H`, `unsafe_atomic_op1`, `unsafe_atomic_op2`

## Control Flow
`arch_futex_atomic_op_inuser()` enters a scoped user-access region, dispatches to the requested arithmetic/logical operation, and uses extable fixups to convert page faults into `-EFAULT`; cmpxchg follows the same pattern with a locked compare-exchange sequence.

## Dependencies
- Direct includes: `<linux/futex.h>`, `<linux/uaccess.h>`, `<asm/asm.h>`, `<asm/errno.h>`, `<asm/processor.h>`, `<asm/smap.h>`.
- Build signal from the file itself: approximately 98 lines of declarations/macros, which indicates this header is a non-trivial architecture contract.

## Integration Points
Used by the generic futex code when it needs architecture-provided atomic operations on user addresses.

## Risks
This code combines locking semantics, user-access fault handling, and inline assembly retry loops. Any mistake can create wrong futex semantics, silent user-memory corruption, or fault-path bugs.

## Test/Build Signals
- Compile-time signal: this header must type-check against its direct includes and any configuration-guarded stubs or declarations it exposes.
- Runtime signal: correctness is inferred from the subsystems that include it, because the header itself mostly defines interfaces, constants, inline helpers, or data layout rather than standalone execution.
