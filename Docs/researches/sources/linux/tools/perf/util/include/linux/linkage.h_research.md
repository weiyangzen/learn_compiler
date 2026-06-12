# Research: sources/linux/tools/perf/util/include/linux/linkage.h

## Purpose
This header provides perf's user-space copy of kernel linkage macros needed by imported assembly, especially x86 memory routines. It gives assembler code standard symbol start, end, alias, alignment, and linkage annotations.

## Important APIs/Data Structures
Key macros include `ASM_NL`, `__ALIGN`, `__ALIGN_STR`, `SYM_T_FUNC`, `SYM_A_ALIGN`, `SYM_L_GLOBAL`, `SYM_L_WEAK`, `SYM_L_LOCAL`, `SYM_ENTRY`, `SYM_START`, `SYM_END`, and `SYM_ALIAS`. Function-specific wrappers include `SYM_FUNC_START`, `SYM_FUNC_START_LOCAL`, `SYM_FUNC_START_WEAK`, `SYM_FUNC_END`, `SYM_FUNC_ALIAS`, `SYM_FUNC_ALIAS_LOCAL`, `SYM_FUNC_ALIAS_WEAK`, `SYM_FUNC_ALIAS_MEMFUNC`, `SYM_TYPED_START`, `SYM_TYPED_FUNC_START`, and `SYM_PIC_ALIAS`.

## Control Flow
There is no runtime control flow. The assembler-facing macros expand into directives such as `.globl`, `.weak`, `.align`, `.type`, `.set`, `.size`, and labels.

## Dependencies
The macro values assume GNU assembler-compatible syntax and `STT_FUNC` availability from assembler or included headers. It intentionally avoids kernel CFI-specific behavior by mapping typed starts to ordinary starts.

## Integration Points
Imported assembly sources use these macros to define callable functions and aliases in perf tool objects. The header is part of the compatibility layer that lets kernel assembly build outside the kernel tree.

## Risks
Assembler syntax is toolchain-sensitive, especially `ASM_NL`, alignment directives, and symbol type directives. Incorrect alias size or symbol annotations can affect linking, profiling symbols, or unwind/debug metadata.

## Test/Build Signals
The primary signal is successful assembly and linking of perf objects using kernel-derived assembly. Symbol table inspection can verify expected global, weak, local, alias, type, size, and alignment metadata.
