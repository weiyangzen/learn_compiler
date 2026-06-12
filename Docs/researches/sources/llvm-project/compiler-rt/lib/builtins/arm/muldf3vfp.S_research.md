# Research: sources/llvm-project/compiler-rt/lib/builtins/arm/muldf3vfp.S

## Purpose
This is a VFP-backed double-precision multiplication helper.

## Important APIs/Data Structures
Exports `__muldf3vfp`. The public routine uses direct VFP arithmetic in hard-float mode and otherwise marshals GPR ABI operands into scratch VFP registers before moving the result back.

## Control Flow
Control flow is straight-line after the compile-time ABI split: move operands if needed, execute the VFP arithmetic instruction, copy the result to the ABI return registers, and return.

## Dependencies
Includes `../assembly.h`. It depends on `COMPILER_RT_ARMHF_TARGET`, VFP scalar instructions, and `assembly.h` symbol/VMOV helpers.

## Integration Points
The helper bridges compiler-rt builtin names to hardware VFP instructions for ARM hard-float and Darwin-style GPR calling conventions.

## Risks
Risks are ABI register placement, endian-sensitive double moves, VFP exception/rounding behavior, and assembling only for targets that provide the required VFP opcode.

## Test/Build Signals
Build signals are successful assembly in hard-float and non-hard-float configurations. Runtime tests should compare results and condition-code outcomes against the platform VFP behavior, including zero, infinities, NaNs, signed values, and boundary conversions where applicable.

## Source Notes
This report is based on the listed file only. The file has 33 source lines. Exported or macro-level symbols detected here: `__muldf3vfp`. Includes detected here: `../assembly.h`.
