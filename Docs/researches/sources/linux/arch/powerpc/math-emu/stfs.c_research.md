# Research: sources/linux/arch/powerpc/math-emu/stfs.c

## Purpose
Stores a double-format FPR operand as single precision to user memory, honoring soft-fp conversion and trap gating before the actual write.

## Important APIs/Data Structures
Important APIs are `FP_UNPACK_DP`, `FP_CONV(S, D, ...)`, `_FP_PACK_CANONICAL`, `_FP_PACK_RAW_1_P`, and `__FPU_TRAP_P`.

## Control Flow
The helper unpacks the source double, converts it to single precision, canonicalizes the internal single state, and only copies the 32-bit float to user memory if no exception is pending or the exception is not trapping. It returns `FP_CUR_EXCEPTIONS` either way.

## Dependencies
Depends on uaccess, soft-fp single/double support, and direct FPSCR trap checks.

## Integration Points
Dispatched by `math.c` for `STFS` forms.

## Risks
The key risk is the split between computing a result and conditionally suppressing the memory write when a trap is enabled. That is correct architecturally but easy to break if someone simplifies the function into an unconditional store.

## Test/Build Signals
Built only in full emulation mode.
