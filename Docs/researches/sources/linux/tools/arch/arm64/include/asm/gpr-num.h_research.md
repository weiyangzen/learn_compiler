# Research: sources/linux/tools/arch/arm64/include/asm/gpr-num.h

## Purpose
- Centralizes arm64 general-purpose register numbers for assembler/C macro generation in tool-side arm64 headers.

## Important APIs/Data Structures
- `__DEFINE_ASM_GPR_NUMS` expands to `.equ` definitions for `__ASM_GPR_NUM_x0` through `x30`.
- The generated numbers provide stable symbolic register IDs for macros that need to emit AArch64 instruction encodings.
- The header guard `__ASM_GPR_NUM_H` prevents duplicate assembler definitions.

## Control Flow
- No runtime control flow exists; including code expands or ignores the register-number macro.
- Consumers opt in by invoking `__DEFINE_ASM_GPR_NUMS` from assembler contexts that need numeric register aliases.

## Dependencies
- No local include dependencies beyond the assembler or C preprocessor.
- Expected to be included by arm64 low-level headers such as `sysreg.h`.

## Integration Points
- Feeds instruction-encoding macros that need an integer Rt/Rn field while still referring to architectural register names.
- Useful for shared C/assembler headers where direct register token manipulation is not portable.

## Risks
- Because this mirrors architecture ABI or kernel-side definitions for tools, local edits can silently desynchronize perf, KVM, or utility builds from the kernel contract.
- An incorrect register number breaks emitted instruction encodings in a way the C compiler may not detect.
- The macro is intentionally narrow and does not define SP/ZR aliases, so consumers must handle those encodings explicitly.

## Test/Build Signals
- Build signal is successful preprocessing or compilation of a tool that includes this header; there is no standalone unit test in the file itself.
- Assembler output using the generated `.equ` values is the practical verification signal.
