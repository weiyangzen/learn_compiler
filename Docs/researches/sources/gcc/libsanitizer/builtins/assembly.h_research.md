# Research: sources/gcc/libsanitizer/builtins/assembly.h

## Purpose
`builtins/assembly.h` is a shared assembler-support header for compiler-rt/libsanitizer assembly sources. It abstracts platform object-format differences, function declaration syntax, visibility, control-flow integrity metadata, text-section configuration, and ARM/AArch64-specific code-generation helpers.

## Important APIs/data structures
- Object-format and visibility macros:
  - `HIDDEN(name)`, `LOCAL_LABEL(name)`, `FILE_LEVEL_DIRECTIVE`, `SYMBOL_IS_FUNC(name)`, `CONST_SECTION`, `NO_EXEC_STACK_DIRECTIVE`
- Section and alignment helpers:
  - `TEXT_SECTION`
  - `FUNC_ALIGN`
- GNU property note support:
  - `GNU_PROPERTY(...)`
  - `GNU_PROPERTY_BTI_PAC_GCS`
  - BTI/PAC/GCS flag constants and `BTI_C`, `BTI_J`
- CFI helpers:
  - `CFI_START`, `CFI_END`
- ARM/Thumb helpers:
  - `DEFINE_CODE_STATE`, `DECLARE_FUNC_ENCODING`
  - `IT`, `ITT`, `ITE`, `JMP`, `JMPc`, `POP_PC`, `WIDE`
  - `PACBTI_LANDING`, `PAC_RETURN`
- Symbol construction and function declaration macros:
  - `SYMBOL_NAME`, `FUNC_SYMBOL`
  - `DEFINE_COMPILERRT_FUNCTION`
  - `DEFINE_COMPILERRT_THUMB_FUNCTION`
  - `DEFINE_COMPILERRT_PRIVATE_FUNCTION`
  - `DEFINE_COMPILERRT_PRIVATE_FUNCTION_UNMANGLED`
  - `DEFINE_COMPILERRT_OUTLINE_FUNCTION_UNMANGLED`
  - `DEFINE_COMPILERRT_FUNCTION_ALIAS`
  - `DEFINE_AEABI_FUNCTION_ALIAS`
  - `END_COMPILERRT_FUNCTION`
  - `END_COMPILERRT_OUTLINE_FUNCTION`

## Control flow
This header does not implement runtime control flow directly; it standardizes how assembly files define control flow and symbols across targets. Assembly sources include it, pick the appropriate `DEFINE_*` macro to start a function, emit body instructions, and then close with `END_*` macros. On supported AArch64/ARM targets it also emits BTI/PAC/GCS notes or landing instructions so the generated assembly integrates with modern control-flow hardening policies.

## Dependencies
- Optional `<cet.h>` inclusion under `__CET__`.
- `int_endianness.h` on ARM for `VMOV_TO_DOUBLE` / `VMOV_FROM_DOUBLE`.
- Toolchain predefined macros describing OS, architecture, ABI, and control-flow hardening capabilities.

## Integration points
- Used by low-level assembly sources across compiler-rt/libsanitizer, including sanitizer runtime assembly stubs.
- Encodes platform object-format conventions for Apple Mach-O, ELF, and COFF-like environments.
- The `FUNC_SYMBOL` handling for `__arm64ec__` shows integration with hybrid ARM64EC symbol naming on Windows.

## Risks
- This header is shared infrastructure: a small macro change can affect many unrelated assembly objects across architectures.
- Much of the logic is preprocessor- and toolchain-dependent, so silent behavior differences can appear when compilers add or remove feature macros.
- Security-property emission (BTI/PAC/GCS, GNU property notes, no-exec-stack markers) is easy to regress if a target-specific branch is edited incorrectly.

## Test/build signals
- Successful assembly of multiple architecture-specific runtime sources is the immediate build signal.
- Platform validation should include symbol visibility, unwind metadata, no-exec-stack notes, and ARM/AArch64 hardening-property emission where supported.
- The explicit `.att_syntax` selection for x86 assembler builds shows the header expects direct inclusion by real assembly files, not C/C++ inline asm only.
