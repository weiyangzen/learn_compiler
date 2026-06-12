# Research: sources/llvm-project/compiler-rt/lib/builtins/arm/fixunssfsivfp.S

## Purpose
This helper converts a single-precision floating value to a unsigned 32-bit integer using VFP conversion instructions.

## Important APIs/Data Structures
Exports `__fixunssfsivfp`. `vcvt` performs the FP-to-integer conversion and `vmov` returns the scalar integer in `r0`; hard-float consumes `s0`/`d0`, while the alternate ABI path first loads scratch VFP registers from GPR inputs.

## Control Flow
Control flow has no runtime branches beyond the ABI compile-time split: marshal arguments, convert, move the result, and return.

## Dependencies
Includes `../assembly.h`. It depends on `COMPILER_RT_ARMHF_TARGET`, VFP scalar instructions, and `assembly.h` symbol/VMOV helpers.

## Integration Points
The helper bridges compiler-rt builtin names to hardware VFP instructions for ARM hard-float and Darwin-style GPR calling conventions.

## Risks
Risks are VFP conversion saturation/rounding behavior, ABI mismatch between hard-float and GPR calling conventions, and double-register marshalling on endian variants.

## Test/Build Signals
Build signals are successful assembly in hard-float and non-hard-float configurations. Runtime tests should compare results and condition-code outcomes against the platform VFP behavior, including zero, infinities, NaNs, signed values, and boundary conversions where applicable.

## Source Notes
This report is based on the listed file only. The file has 35 source lines. Exported or macro-level symbols detected here: `__fixunssfsivfp`. Includes detected here: `../assembly.h`.
