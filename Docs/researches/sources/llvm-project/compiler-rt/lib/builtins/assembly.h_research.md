# Research: sources/llvm-project/compiler-rt/lib/builtins/assembly.h

## Purpose
Defines the assembler portability layer used by compiler-rt builtins: symbol spelling, visibility, section directives, function entry/exit macros, ARM/Thumb state selection, branch helpers, CFI markers, and ARM double-register move helpers.

## Important APIs/Data Structures
Important macros include `ARM_HAS_BX`, `BTI_C`, `BTI_FLAG`, `BTI_J`, `CFI_END`, `CFI_START`, `COMPILERRT_ASSEMBLY_H`, `CONST_SECTION`, `DECLARE_FUNC_ENCODING`, `DECLARE_SYMBOL_VISIBILITY`, `DECLARE_SYMBOL_VISIBILITY_UNMANGLED`, `DEFINE_AEABI_FUNCTION_ALIAS`, `DEFINE_CODE_STATE`, `DEFINE_COMPILERRT_FUNCTION`. The file also defines `SYMBOL_NAME`, `DEFINE_COMPILERRT_FUNCTION`, `DEFINE_COMPILERRT_THUMB_FUNCTION`, private-function variants, `DEFINE_COMPILERRT_FUNCTION_ALIAS`, `END_COMPILERRT_FUNCTION`, `JMP`, `POP_PC`, and `VMOV_TO_DOUBLE`/`VMOV_FROM_DOUBLE`.

## Control Flow
The header is preprocessor-driven. Platform blocks choose Mach-O, ELF, or COFF directives; ARM blocks derive Thumb-1, Thumb-2, or ARM code state; later macros expand into concrete labels, `.globl` declarations, type metadata, visibility, and target-specific return sequences.

## Dependencies
Includes `cet.h`, `int_endianness.h`. It depends on compiler predefined macros such as `__arm__`, `__thumb__`, `__thumb2__`, `__ELF__`, `__APPLE__`, and endian definitions.

## Integration Points
Every assembly file in this subset relies on this header for stable symbol names and ABI-sensitive prologues. The VFP wrappers also rely on its endian-aware double move helpers.

## Risks
Risks concentrate in conditional assembly: a wrong platform branch changes exported names or section attributes, while incorrect Thumb/ARM state detection can produce invalid interworking code.

## Test/Build Signals
Build signals are assembler acceptance across ELF, Mach-O, ARM, Thumb-1, and Thumb-2 configurations, plus symbol table checks for aliases, hidden/private helpers, `.note.GNU-stack`, and endian-correct VFP moves.

## Source Notes
This report is based on the listed file only. The file has 366 source lines. Exported or macro-level symbols detected here: none declared in this file. Includes detected here: `cet.h`, `int_endianness.h`.
