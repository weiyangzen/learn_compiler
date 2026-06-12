# Research: sources/linux/arch/powerpc/math-emu/lfs.c

## Purpose
Loads a single-precision value from user memory, converts it to the internal double-format FPR representation, and preserves NaN payload handling explicitly.

## Important APIs/Data Structures
Important APIs are `copy_from_user`, `FP_UNPACK_S`, `FP_CONV(D, S, ...)`, and either `_FP_PACK_RAW_2_P` or `__FP_PACK_D` depending on whether the converted value is NaN.

## Control Flow
The helper copies a 32-bit float from user memory, unpacks it as single precision, converts it to double-format internal state, and then either packs a raw NaN representation or a normal double result into the destination FPR image.

## Dependencies
Depends on uaccess plus both single and double soft-fp headers.

## Integration Points
Dispatched by `math.c` for `LFS` and its indexed/update forms.

## Risks
NaN handling is the interesting risk area: the explicit raw-pack branch means this file is preserving a specific architectural NaN representation policy rather than using one generic pack path.

## Test/Build Signals
Built only in full emulation mode.
