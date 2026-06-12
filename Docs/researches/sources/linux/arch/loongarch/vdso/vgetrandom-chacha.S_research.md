# Research: sources/linux/arch/loongarch/vdso/vgetrandom-chacha.S

## Purpose
This assembly file provides a LoongArch ChaCha20 block generator used by the vDSO `getrandom` implementation. It produces keystream blocks without spilling sensitive state to the stack beyond preserved callee-saved registers.

## Important APIs/data structures
- `__arch_chacha20_blocks_nostack`.
- Macro `OP_4REG` for applying one operation over four registers.
- Register naming convention for the ChaCha state words, counter, and temporary copies.

## Control flow
- The function saves the callee-saved registers required by the ABI while keeping the ChaCha working state out of stack spill slots.
- It initializes the constant words `"expand 32-byte k"`, loads the key and 64-bit counter, and loops over `nblocks`.
- For each block it constructs the 16-word ChaCha state, runs 10 double-rounds using unrolled vector-like four-register macros, adds the original constants/key/counter back, writes 64 output bytes, increments the 64-bit counter, and advances the output pointer.
- Before return it stores the updated counter, zeroes registers that held sensitive data, restores saved registers, and returns.

## Dependencies
- LoongArch assembly and register macros.
- Called from the generic vDSO getrandom glue.

## Integration points
- Supplies the architecture-specific ChaCha primitive used by the vDSO `__vdso_getrandom` path.
- Must interoperate with the generic constant-time getrandom implementation assumptions.

## Risks
- Cryptographic assembly is maintenance-sensitive; subtle instruction or register-order errors compromise output correctness.
- The function intentionally minimizes stack exposure, so future ABI-related edits must avoid introducing spills of key material.

## Test/build signals
- Runtime signals: vDSO getrandom should produce correct pseudorandom output and monotonically update the counter.
- Structural signal: explicit register zeroing of sensitive state before return.
