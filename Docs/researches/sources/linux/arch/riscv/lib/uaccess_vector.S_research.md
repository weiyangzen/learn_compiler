# Research: sources/linux/arch/riscv/lib/uaccess_vector.S

## Purpose
Implements the vectorized usercopy inner loop and fault fixups for RISC-V vector-enabled kernels.

## Important APIs/data structures
- `__asm_vector_usercopy` and `__asm_vector_usercopy_sum_enabled`.
- Uses `vsetvli`, `vle8.v`, `vse8.v`, and `CSR_VSTART`.

## Control flow
- The non-SUM-enabled entry temporarily enables `SR_SUM`, calls the SUM-enabled worker, then disables `SR_SUM`.
- The worker repeatedly sets a vector length for the remaining byte count, vector-loads bytes from user memory, vector-stores them to the destination, and decrements the remaining count.
- Load faults return the current remaining byte count.
- Store faults reconstruct the true remaining byte count using `CSR_VSTART` so scalar fallback can skip already-stored bytes.

## Dependencies
- Vector ISA, exception tables, and uaccess privilege-state handling.

## Integration points
- Called through the C wrapper in `riscv_v_helpers.c` and frontends in `uaccess.S`.

## Risks
- Correct interpretation of `CSR_VSTART` is necessary for fault-recovery accounting.
- Naming and SUM-handling conventions must stay synchronized with the C wrapper; otherwise the wrong privilege state could be assumed.

## Test/build signals
- Built only with MMU plus vector ISA support.
- Runtime signals are correct large usercopy behavior, vector fault recovery, and fallback handoff with accurate remaining-byte counts.
