# Research: sources/linux/arch/riscv/lib/strrchr.S

## Purpose
Implements `strrchr` by scanning a string once while remembering the latest matching position.

## Important APIs/data structures
- `strrchr` with weak alias `__pi_strrchr`.

## Control flow
- Masks the target character to one byte.
- Iterates over the string, updating the return register whenever a match is found.
- Stops on NUL and returns the last stored match or `0`.

## Dependencies
- None beyond standard assembly helpers.

## Integration points
- Exported architecture string primitive.

## Risks
- Minimal; the implementation is intentionally scalar and direct.

## Test/build signals
- Build signal mirrors other string helpers.
- Runtime signal is correct last-match behavior including searches for `'\0'`.
