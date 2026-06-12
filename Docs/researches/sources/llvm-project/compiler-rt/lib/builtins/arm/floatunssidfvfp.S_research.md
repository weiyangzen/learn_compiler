# Research: sources/llvm-project/compiler-rt/lib/builtins/arm/floatunssidfvfp.S

## Purpose
This helper converts a unsigned 32-bit integer to a double-precision floating value using VFP.

## Important APIs/Data Structures
Exports `__floatunssidfvfp`. `vmov` loads the integer into an `s` register and `vcvt` produces the requested FP format; the GPR ABI path moves the result back to `r0` or an `r0`/`r1` pair as needed.

## Control Flow
Control flow is a compile-time hard-float versus GPR ABI split with a single conversion path in each branch.

## Dependencies
Includes `../assembly.h`. It depends on `COMPILER_RT_ARMHF_TARGET`, VFP scalar instructions, and `assembly.h` symbol/VMOV helpers.

## Integration Points
The helper bridges compiler-rt builtin names to hardware VFP instructions for ARM hard-float and Darwin-style GPR calling conventions.

## Risks
Risks are exact ABI return placement, unsigned versus signed conversion opcode selection, and requiring VFP availability in the target feature set.

## Test/Build Signals
Build signals are successful assembly in hard-float and non-hard-float configurations. Runtime tests should compare results and condition-code outcomes against the platform VFP behavior, including zero, infinities, NaNs, signed values, and boundary conversions where applicable.

## Source Notes
This report is based on the listed file only. The file has 34 source lines. Exported or macro-level symbols detected here: `__floatunssidfvfp`. Includes detected here: `../assembly.h`.
