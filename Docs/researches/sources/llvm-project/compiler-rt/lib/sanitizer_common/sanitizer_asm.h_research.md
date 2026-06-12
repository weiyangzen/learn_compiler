# Research: sources/llvm-project/compiler-rt/lib/sanitizer_common/sanitizer_asm.h

## Purpose

This header centralizes assembly helper macros for sanitizer runtimes. It abstracts CFI directives, function annotations, tail calls, interceptor trampolines, symbol naming, executable-stack directives, and target-specific security instructions across architectures and object formats.

## Important APIs/Data Structures

Key macro groups include `CFI_*` and `CFI_INL_*` for unwind directives, `ASM_STARTPROC`/`ASM_ENDPROC`, `C_ASM_STARTPROC`/`C_ASM_ENDPROC`, `ASM_TAIL_CALL` and `C_ASM_TAIL_CALL`, `ASM_PREEMPTIBLE_SYM`, `ASM_HIDDEN`, `ASM_TYPE_FUNCTION`, `ASM_SIZE`, `ASM_SYMBOL`, `ASM_SYMBOL_INTERCEPTOR`, `ASM_WRAPPER_NAME`, `ASM_TRAMPOLINE_ALIAS`, `ASM_INTERCEPTOR_TRAMPOLINE`, `ASM_INTERCEPTOR_TRAMPOLINE_SUPPORT`, `NO_EXEC_STACK_DIRECTIVE`, and `_CET_ENDBR`.

## Control Flow

The preprocessor selects definitions based on compiler support, architecture, OS/object format, and security features. On AArch64 with BTI, procedure start macros include the `hint #34` landing pad. On supported non-Apple architectures, interceptor trampoline macros create weak aliases and a trampoline that tail-calls the real interceptor symbol.

## Dependencies

This file relies on compiler predefined macros and `SANITIZER_STRINGIFY` from sanitizer internal definitions when used through runtime assembly sources. It conditionally includes `<cet.h>` for x86 CET end-branch support.

## Integration Points

Sanitizer assembly interceptors, low-level runtime entry points, and trampoline definitions include this header to produce portable assembly across ELF, Mach-O, Windows-adjacent build modes, and multiple CPU families.

## Risks

Macro precedence in architecture/object-format checks is delicate; a wrong branch can produce invalid assembly or broken symbol interposition. Trampoline definitions must stay synchronized with interception support. Security-instruction handling must match platform ABI expectations for BTI and CET.

## Test/Build Signals

Signals are cross-architecture compiler-rt builds, assembler tests for interceptors, link tests validating weak trampoline aliases, unwind tests relying on CFI, and hardening-enabled builds for AArch64 BTI and x86 CET.
