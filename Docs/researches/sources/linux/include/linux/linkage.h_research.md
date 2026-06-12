# Research: sources/linux/include/linux/linkage.h

## Purpose
`linkage.h` defines generic C and assembly linkage annotations for kernel symbols. It standardizes asmlinkage declarations, weak syscall aliases, page-aligned sections, and assembly symbol start/end/type macros used by architecture and low-level code.

## Important APIs/Data Structures
Important C-side macros include `asmlinkage`, `cond_syscall`, `SYSCALL_ALIAS`, `__page_aligned_data`, `__page_aligned_bss`, and `asmlinkage_protect`. Assembly-side macros define symbol types (`SYM_T_FUNC`, `SYM_T_OBJECT`, `SYM_T_NONE`), alignments, linkage classes, deprecated `ENTRY`/`END` wrappers, generic `SYM_ENTRY`/`SYM_START`/`SYM_END`/`SYM_ALIAS`, function/code/data start/end macros, and alias helpers.

## Control Flow
Most behavior is compile-time macro expansion. In C, weak syscall and alias macros emit assembler directives. In assembly, symbol macros emit `.globl`/`.weak`, alignment, labels, `.type`, `.size`, and alias directives so objtool, linkers, kallsyms, and debuggers see correct symbol metadata.

## Dependencies
It includes compiler types, stringification, export helpers, and `<asm/linkage.h>`, allowing architectures to override defaults. Assembly behavior depends on `__ASSEMBLY__`, `LINKER_SCRIPT`, and `CONFIG_ARCH_USE_SYM_ANNOTATIONS`.

## Integration Points
System-call entry points, architecture assembly, low-level exception/interrupt code, linker-visible data, and kernel C ABI boundaries use this header. Objtool relies on accurate distinction between function and non-C code symbols.

## Risks
Incorrect annotations can break unwinding, objtool validation, kallsyms, livepatching, ftrace, or linker symbol sizes. Deprecated macros remain for compatibility but new assembly should use `SYM_*` forms. Architecture overrides must preserve generic semantics.

## Test/Build Signals
Build signals include architecture assembly compilation, objtool checks, syscall alias generation, and linker script processing. Runtime/debug signals include correct stack traces, kallsyms symbol sizes, ftrace/livepatch behavior, and weak syscall fallback to `sys_ni_syscall`.
