# Research: sources/linux/arch/riscv/lib/strchr.S

## Purpose
Implements a straightforward byte-by-byte `strchr` search for RISC-V.

## Important APIs/data structures
- `strchr` and weak alias `__pi_strchr`.

## Control flow
- Masks the input character to one byte.
- Scans forward until it finds either the target byte or the terminating NUL.
- Returns the matching address or `0`.

## Dependencies
- None beyond standard calling convention.

## Integration points
- Exported as the architecture string helper when the assembly string routines are built.

## Risks
- None beyond normal string helper assumptions; behavior is intentionally simple and scalar.

## Test/build signals
- Build signal is inclusion when KASAN generic/tagged string replacements are not suppressing arch string helpers.
- Runtime signal is correct first-match and not-found behavior.
