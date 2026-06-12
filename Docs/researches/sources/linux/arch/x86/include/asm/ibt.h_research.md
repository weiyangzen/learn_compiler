# Research: sources/linux/arch/x86/include/asm/ibt.h

## Purpose
Declares x86 Indirect Branch Tracking support macros, ENDBR generation helpers, sealing exemptions, and state-save helpers for kernels built with CET/IBT enabled.

## Important APIs/Data Structures
- Exported or inline routines: `is_endbr`, `ibt_save`, `ibt_restore`
- Important macros/constants: `_ASM_X86_IBT_H`, `HAS_KERNEL_IBT`, `ASM_ENDBR`, `ASM_ENDBR`, `__noendbr`, `IBT_NOSEAL`, `ENDBR`, `ENDBR`, `HAS_KERNEL_IBT`, `ASM_ENDBR`, `IBT_NOSEAL`, `__noendbr` (plus 2 more in the file)

## Control Flow
At build time the header decides whether IBT is active; helper macros emit ENDBR in C or assembly, `IBT_NOSEAL()` marks exceptions for objtool, and runtime helpers detect or temporarily disable/restore IBT state.

## Dependencies
- Direct includes: `<linux/types.h>`.
- Build signal from the file itself: approximately 117 lines of declarations/macros, which indicates this header is a non-trivial architecture contract.

## Integration Points
Consumed by assembly, objtool, alternatives, ftrace, and any code that must reason about whether ENDBR instructions are present, patchable, or intentionally preserved.

## Risks
IBT is both a security and toolchain contract. Wrong ENDBR emission or detection can break control-flow enforcement, objtool sealing, or runtime patching.

## Test/Build Signals
- Compile-time signal: this header must type-check against its direct includes and any configuration-guarded stubs or declarations it exposes.
- Runtime signal: correctness is inferred from the subsystems that include it, because the header itself mostly defines interfaces, constants, inline helpers, or data layout rather than standalone execution.
