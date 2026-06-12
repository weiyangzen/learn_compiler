# Research: sources/linux/include/linux/annotate.h

## Purpose
This header provides objtool annotation macros for assembly and inline assembly. The annotations describe special control-flow or data-section facts that static validation cannot infer safely.

## Important APIs and Data Structures
When `CONFIG_OBJTOOL` is enabled, `__ASM_ANNOTATE()` emits records into discardable annotation sections. C-facing macros include `ASM_ANNOTATE_LABEL()`, `ASM_ANNOTATE()`, `ASM_ANNOTATE_DATA()`, `ANNOTATE_INTRA_FUNCTION_CALL`, `ANNOTATE_UNRET_BEGIN`, `ANNOTATE_REACHABLE(label)`, `ANNOTATE_NOCFI_SYM(sym)`, and `ANNOTATE_DATA_SPECIAL`. Assembly-facing `.macro` definitions expose analogous `ANNOTATE` and `ANNOTATE_DATA` forms, plus named wrappers such as `ANNOTATE_NOENDBR`, `ANNOTATE_RETPOLINE_SAFE`, and `ANNOTATE_IGNORE_ALTERNATIVE`.

## Control Flow
With objtool enabled, macro expansion emits metadata into `.discard.annotate_insn` or `.discard.annotate_data`; no runtime branch is introduced. With objtool disabled, C macros expand to empty strings or empty macro bodies so annotated source still builds.

## Dependencies
The header depends on `linux/objtool_types.h` for annotation type values and on assembler support for `.pushsection`, `.long`, and local labels. Some macros are valid only outside `__ASSEMBLY__`, while others are assembly-only.

## Integration Points
The annotations integrate with objtool validation, control-flow integrity exceptions, retpoline/no-ENDBR handling, livepatch special-section extraction, and architecture assembly that needs to describe non-standard flow to tooling.

## Risks
Annotations can suppress real validation failures, especially `ANNOTATE_NOCFI_SYM()`, which the comments warn should be used sparingly. Placement matters: `ANNOTATE_UNRET_BEGIN` must appear at the beginning of a global symbol or it will be ignored. Incorrect labels can produce misleading metadata rather than runtime failures.

## Test and Build Signals
Build signals include successful assembly preprocessing with and without `CONFIG_OBJTOOL`. Validation signals are objtool warnings disappearing only for intended cases, CFI/retpoline checks remaining meaningful, and livepatch tooling finding special data records where expected.
