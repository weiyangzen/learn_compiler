# Research: sources/gcc/libgfortran/m4/iparity.m4

## Purpose
- Generates implementations of the `IPARITY` intrinsic, reducing integer arrays by bitwise XOR.

## Important APIs/Data Structures
- Includes `iparm.m4` and `ifunction.m4`, then expands `ARRAY_FUNCTION`, `MASKED_ARRAY_FUNCTION`, and `SCALAR_ARRAY_FUNCTION`.
- Uses an integer accumulator named `result`, initialized to zero.
- Requires both `HAVE_<atype>` and `HAVE_<rtype>` feature macros for emission.

## Control Flow
- Unmasked sections initialize `result = 0` and XOR every source element into it.
- Masked sections only XOR elements where `*msrc` is true.
- Scalar-mask wrappers defer to the generic template machinery from `ifunction.m4`.

## Dependencies
- Depends on the generic section-reduction framework in `ifunction.m4`.
- Relies on filename-derived type selection from `iparm.m4` and descriptor/runtime helpers from libgfortran.

## Integration Points
- `regenerate.sh` expands this source into per-kind generated C files such as `generated/iparity_*.c`.
- Integrates with the intrinsic dispatch surface through the exported symbols emitted by the template macros.

## Risks
- All semantics are inherited from the shared reduction template, so template bugs change `IPARITY` behavior along with other intrinsics.
- Type inference from filenames must stay in sync with the generated target filenames or the wrong XOR width will be produced.

## Test/Build Signals
- The file’s compact expansion body makes generated behavior easy to validate against masked and unmasked XOR reductions.
- Build output is gated by per-kind `HAVE_GFC_*` macros, so target configuration directly controls which variants exist.
