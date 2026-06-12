# Research: sources/llvm-project/compiler-rt/lib/builtins/arm/extendsfdf2vfp.S

## Purpose
This helper performs a VFP precision conversion from single to double.

## Important APIs/Data Structures
Exports `__extendsfdf2vfp`. `vcvt` is the central API-level instruction; hard-float uses VFP argument/result registers, while the alternate ABI path uses `vmov` or `VMOV_TO_DOUBLE`/`VMOV_FROM_DOUBLE` around scratch registers.

## Control Flow
Control flow is a short compile-time ABI split followed by one conversion instruction and return.

## Dependencies
Includes `../assembly.h`. It depends on `COMPILER_RT_ARMHF_TARGET`, VFP scalar instructions, and `assembly.h` symbol/VMOV helpers.

## Integration Points
The helper bridges compiler-rt builtin names to hardware VFP instructions for ARM hard-float and Darwin-style GPR calling conventions.

## Risks
Risks are correct rounding on truncation, endian-sensitive double register packing, and ensuring the helper is only selected when VFP instructions are legal.

## Test/Build Signals
Build signals are successful assembly in hard-float and non-hard-float configurations. Runtime tests should compare results and condition-code outcomes against the platform VFP behavior, including zero, infinities, NaNs, signed values, and boundary conversions where applicable.

## Source Notes
This report is based on the listed file only. The file has 33 source lines. Exported or macro-level symbols detected here: `__extendsfdf2vfp`. Includes detected here: `../assembly.h`.
