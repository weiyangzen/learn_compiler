# Research: sources/linux/arch/riscv/lib/strncmp.S

## Purpose
Implements bounded string comparison with scalar and optional ZBB-accelerated paths.

## Important APIs/data structures
- `strncmp` with alias `__pi_strncmp`.
- `strncmp_zbb` fast path.

## Control flow
- Scalar path compares at most `count` bytes, stopping on mismatch or NUL.
- ZBB path requires alignment, adjusts the comparison limit to a word boundary, compares whole words while checking for embedded NULs, then falls back to byte comparison near the bound or on misalignment.

## Dependencies
- Alternative patching and ZBB/toolchain support.

## Integration points
- Exported bounded string compare primitive.

## Risks
- Limit arithmetic must avoid reading/comparing beyond the caller’s byte bound in ways that alter result semantics.

## Test/build signals
- ZBB configuration controls fast-path inclusion.
- Runtime signal is correct comparison result when the bound truncates before mismatch or terminator.
