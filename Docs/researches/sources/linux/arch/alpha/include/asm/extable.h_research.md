# Research: sources/linux/arch/alpha/include/asm/extable.h

## Purpose
This header defines the Alpha exception-table entry format and the fixup helper used to recover from faulting instruction sequences such as user memory accesses.

## Important APIs/data structures
- `struct exception_table_entry`: stores a 32-bit relative instruction offset plus packed fixup info (`nextinsn`, `errreg`, `valreg`).
- `fixup_exception(map_reg, _fixup, pc)`: macro that zeroes the target value register, stores `-EFAULT` in the chosen error register, and computes the new program counter.
- `ARCH_HAS_RELATIVE_EXTABLE` and `swap_ex_entry_fixup(...)`.

## Control flow
At fault-recovery time, `fixup_exception` inspects `valreg` and `errreg`. If either is not register 31, it writes zero or `-EFAULT` into the mapped register set, then returns the adjusted continuation PC (`pc + nextinsn`). No instruction decoding is needed because the packed fixup data mirrors a MEM-format instruction layout.

## Dependencies
- Generic exception-table framework and Alpha register-mapping helpers provided by callers.
- `-EFAULT` error code definitions.

## Integration points
- Used by inline assembly sequences such as the Alpha futex/user-access LL/SC loops via `EXC(...)` annotations.
- Fits into the generic kernel exception-table sorting and lookup machinery.

## Risks
- Packed bitfield interpretation must stay exactly aligned with assembler-emitted fixups.
- If callers map registers incorrectly, the recovery path will corrupt state instead of repairing it.

## Test/build signals
- Build signal is successful assembly/C integration for faultable user-access sequences.
- Runtime signals include graceful `-EFAULT` returns instead of fatal traps on recoverable faults.
