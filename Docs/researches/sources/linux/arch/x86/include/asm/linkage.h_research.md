# Research: sources/linux/arch/x86/include/asm/linkage.h

## Purpose
Defines x86-specific linkage and assembly symbol macros, especially the return-sequence, function-alignment, CET/IBT, and CFI layout rules used by low-level x86 assembly.

## Important APIs/Data Structures
- `notrace`, `_THIS_IP_`, `RET`, and `ASM_RET` tailor x86 function metadata and return instruction generation.
- `__CFI_TYPE()` and the `CFI_PRE_PADDING`/`CFI_POST_PADDING` macros define the assembly layout for kernel CFI type records under call padding.
- `SYM_TYPED_FUNC_START()`, `SYM_FUNC_START*()`, and `SYM_PIC_ALIAS()` are the main symbol-start helpers used across x86 assembly.

## Control Flow
- Return-sequence generation switches between a direct `ret`, `ret; int3`, and a jump to `__x86_return_thunk` depending on mitigation config.
- CFI record placement changes when `CONFIG_CALL_PADDING` is enabled, because patchable-function-entry rearranges the space around the function symbol.
- The header also injects `ENDBR` for typed indirect-callable globals, reflecting CET/IBT integration.

## Dependencies
- Depends on stringification helpers and the x86 IBT header.
- Many branches are driven by Kconfig options such as `CONFIG_MITIGATION_RETHUNK`, `CONFIG_MITIGATION_SLS`, `CONFIG_CALL_PADDING`, and `CONFIG_UML`.

## Integration Points
- Used by low-level entry code, assembly routines, startup code, and code-generation macros throughout x86.
- The `SYM_PIC_ALIAS()` helper explicitly exposes selected symbols to arch/x86 boot code by emitting `__pi_` aliases.

## Risks
- Changing these macros can alter symbol layout, CFI expectations, or the exact return sequence emitted in every x86 assembly object.
- Misunderstanding the interaction with call padding or IBT can produce subtle boot-time or objtool validation failures.

## Test/Build Signals
- Relevant build signals are the many mitigation and call-padding configs, plus 32-bit vs 64-bit mode.
- Objtool, CET/IBT validation, and low-level assembly build success are the practical checks that this contract still holds.
