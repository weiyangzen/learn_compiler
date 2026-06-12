# Research: sources/linux/arch/riscv/lib/strcmp.S

## Purpose
Implements `strcmp` with a simple scalar loop and an optional ZBB-accelerated aligned-word fast path.

## Important APIs/data structures
- `strcmp` with alias `__pi_strcmp`.
- Alternative-patched branch to `strcmp_zbb`.

## Control flow
- Default path compares bytes until mismatch or NUL.
- ZBB path first checks combined alignment, then compares whole words while using `orc.b` to detect NUL bytes efficiently.
- On a word mismatch without NULs, it byte-reverses on little-endian systems and synthesizes a `<0`/`>0` result branchlessly.

## Dependencies
- Alternative patching plus optional ZBB ISA/toolchain support.

## Integration points
- Exported architecture string comparison primitive.

## Risks
- Word-path correctness depends on endianness fixups and alignment checks.
- Alternative patching must only jump to the ZBB body on systems/toolchains that support the required instructions.

## Test/build signals
- Build/runtime variation depends on `CONFIG_RISCV_ISA_ZBB` and toolchain support.
- Functional signal is correct ordering/equality results for aligned and misaligned strings.
