# Research: sources/gcc/libsanitizer/sanitizer_common/sanitizer_asm.h

## Purpose
Collects preprocessor-time assembly portability glue for sanitizer runtimes. It hides platform differences in CFI directives, function prolog/epilog markup, tail-call syntax, symbol naming, and interceptor trampoline generation.

## Important APIs/Data Structures
- CFI macros such as `CFI_STARTPROC`, `CFI_ENDPROC`, `CFI_DEF_CFA_OFFSET`, and `CFI_INL_ADJUST_CFA_OFFSET`.
- Procedure wrappers: `ASM_STARTPROC`, `ASM_ENDPROC`, `C_ASM_STARTPROC`, `C_ASM_ENDPROC`.
- Tail-call helpers: `ASM_TAIL_CALL`, `C_ASM_TAIL_CALL`.
- Symbol helpers: `ASM_PREEMPTIBLE_SYM`, `ASM_HIDDEN`, `ASM_TYPE_FUNCTION`, `ASM_SIZE`, `ASM_SYMBOL`, `ASM_SYMBOL_INTERCEPTOR`.
- Interceptor support:
  `ASM_WRAPPER_NAME`
  `ASM_TRAMPOLINE_ALIAS`
  `ASM_INTERCEPTOR_TRAMPOLINE`
  `ASM_INTERCEPTOR_TRAMPOLINE_SUPPORT`
- `NO_EXEC_STACK_DIRECTIVE` and `_CET_ENDBR` compatibility hooks.

## Control Flow
There is no runtime control flow. The file is purely compile-time selection over architecture, object format, toolchain, and OS macros. The preprocessor chooses whether to emit unwind metadata, which branch instruction encodes a tail call, whether ELF symbols need `@plt`, and whether a target supports dedicated interceptor trampolines.

## Dependencies
- Depends on compiler predefined macros such as `__clang__`, `__GNUC__`, `__ELF__`, architecture macros, and optional `<cet.h>`.
- Uses `SANITIZER_STRINGIFY` from sanitizer internal definitions via inclusion context.

## Integration Points
Included by handwritten assembly files and inline-assembly C/C++ code across libsanitizer. The trampoline macros must remain synchronized with the interception layer because they define exported symbol names and forwarding behavior.

## Risks
- Macro precedence is subtle, especially in expressions like the `__ELF__`/architecture check for `ASM_PREEMPTIBLE_SYM`; portability bugs here can break linking or symbol interposition on one target while remaining invisible elsewhere.
- Trampoline naming differs by architecture and platform; mismatches against `interception.h` will fail at link or runtime interception.
- Because the file is almost entirely macro expansion, mistakes tend to surface late as assembler or linker failures.

## Test/Build Signals
The main signal is successful assembly and linkage on the supported architectures and object formats. Interceptor smoke tests and unwind/backtrace tests are also relevant because they indirectly verify CFI and trampoline macro expansion.
