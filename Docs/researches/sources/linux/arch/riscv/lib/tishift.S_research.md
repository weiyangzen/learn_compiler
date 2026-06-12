# Research: sources/linux/arch/riscv/lib/tishift.S

## Purpose
Supplies 128-bit shift helper routines used by compiler-generated code on 64-bit RISC-V.

## Important APIs/data structures
- `__lshrti3`, `__ashrti3`, `__ashlti3`.
- Inputs are split across `(a1:a0)` with shift count in `a2`.

## Control flow
- Each helper handles the zero-shift fast path, then splits between shifts below 64 bits and shifts of 64 bits or more.
- Results are reconstructed from the two 64-bit halves with the appropriate logical/arithmetic semantics.

## Dependencies
- Compiler runtime expectations for TI-mode helper names.

## Integration points
- Linked into kernel code when the compiler emits these helper calls for wide integer operations.

## Risks
- ABI correctness is critical because these are compiler contracts, not ad hoc helpers.
- Arithmetic-right-shift sign propagation in `__ashrti3` must remain exact.

## Test/build signals
- Built only on `CONFIG_64BIT`.
- Runtime signal is correct behavior of generated 128-bit shifts in kernel code paths that require them.
