# Research: sources/linux/arch/parisc/math-emu/dfcmp.c

## Purpose
- Implements double-precision comparison for PA-RISC floating-point compare instructions.
- Updates the emulator status condition bit according to the supplied comparison predicate and exceptional NaN rules.

## Important APIs/Data Structures
- `dbl_fcmp(dbl_floating_point *leftptr, dbl_floating_point *rightptr, unsigned int cond, unsigned int *status)` is the exported comparison handler.
- The `cond` argument is interpreted through `Equal(cond)`, `Lessthan(cond)`, `Greaterthan(cond)`, `Unordered(cond)`, and `Exception(cond)` macros from `float.h`.
- `Set_status_cbit()` writes the compare outcome into the emulated status word.
- `Dbl_*` helpers provide NaN detection, equality checks, sign tests, and lexicographic word comparison.

## Control Flow
- The function first loads both operands and checks whether either has an infinity exponent, which is the gateway to NaN detection.
- If a signaling NaN is involved, or if a quiet-NaN compare requests exception signaling via `Exception(cond)`, it either returns `INVALIDEXCEPTION` or sets the invalid flag and reports unordered.
- Pure NaN compares that do not trap still set the unordered condition and return success.
- For non-NaN values, the function distinguishes differing-sign comparisons, exact equality, positive same-sign comparisons, and negative same-sign comparisons, because the ordering sense reverses for negative numbers.
- The chosen relation is then mapped through the predicate bits in `cond` and stored via `Set_status_cbit`.

## Dependencies
- Includes `float.h` and `dbl_float.h`.
- Depends on status-register flag helpers and on comparison/field macros such as `Dbl_isequal`, `Dbl_iszero_exponentmantissa`, and `Dbl_isone_sign`.

## Integration Points
- Serves as the compare opcode backend reached from the emulator dispatcher.
- The updated status condition bit feeds later floating-point branch or predicate behavior in the emulated instruction stream.

## Risks
- The interaction between NaN exception signaling and unordered-result reporting is subtle and must match PA-RISC compare semantics exactly.
- Because the outcome is encoded in the emulated status word rather than as a normal compare return value, a caller that ignores `status` would miss the real result.

## Test/Build Signals
- Build signal is straightforward compilation of the compare handler.
- Runtime confirmation is correct ordered/unordered behavior for quiet and signaling NaNs plus proper signed-zero equality handling.
- Regressions would appear as wrong branch behavior after compare instructions or missing invalid exceptions on signaling NaN compares.
