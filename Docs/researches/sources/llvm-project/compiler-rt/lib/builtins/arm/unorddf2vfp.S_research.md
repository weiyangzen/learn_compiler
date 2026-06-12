# Research: sources/llvm-project/compiler-rt/lib/builtins/arm/unorddf2vfp.S

## Purpose
This is a VFP-backed `unorddf` comparison helper for double-precision operands. It compares VFP registers directly on hard-float builds and otherwise moves ABI GPR arguments into VFP scratch registers before comparing.

## Important APIs/Data Structures
Exports `__unorddf2vfp`. The key exported routine returns a boolean integer in `r0`; `vcmp`, `vmrs apsr_nzcv, fpscr`, and conditional moves translate the VFP comparison flags into the runtime ABI result.

## Control Flow
Control flow is deliberately straight-line: select hard-float or GPR argument marshalling at compile time, issue `vcmp`, copy FPSCR flags to APSR, set `r0` under the requested condition, and return through `bx lr`.

## Dependencies
Includes `../assembly.h`. It depends on `COMPILER_RT_ARMHF_TARGET`, VFP scalar instructions, and `assembly.h` symbol/VMOV helpers.

## Integration Points
The helper bridges compiler-rt builtin names to hardware VFP instructions for ARM hard-float and Darwin-style GPR calling conventions.

## Risks
Primary risks are NaN/unordered condition-code interpretation, preserving the intended Darwin-style GPR ABI path, and using the correct single or double register move macros for endian-sensitive double values.

## Test/Build Signals
Build signals are successful assembly in hard-float and non-hard-float configurations. Runtime tests should compare results and condition-code outcomes against the platform VFP behavior, including zero, infinities, NaNs, signed values, and boundary conversions where applicable.

## Source Notes
This report is based on the listed file only. The file has 37 source lines. Exported or macro-level symbols detected here: `__unorddf2vfp`. Includes detected here: `../assembly.h`.
