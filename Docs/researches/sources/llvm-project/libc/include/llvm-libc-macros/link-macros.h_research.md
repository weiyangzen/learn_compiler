# Research: sources/llvm-project/libc/include/llvm-libc-macros/link-macros.h

## Purpose

`sources/llvm-project/libc/include/llvm-libc-macros/link-macros.h` provides portable macro definitions for dynamic linker and ELF link-map interfaces.

## Important APIs and Data Structures

Important macros exported or controlled here include `ElfW`.

## Control Flow

The header is consumed through normal preprocessing: include guards prevent duplicate definitions, conditional blocks select target-specific values, and public headers include this macro bundle through HdrGen metadata.

## Dependencies

Direct includes are `../llvm-libc-types/Elf32_Addr.h`, `../llvm-libc-types/Elf32_Chdr.h`, `../llvm-libc-types/Elf32_Dyn.h`, `../llvm-libc-types/Elf32_Ehdr.h`, `../llvm-libc-types/Elf32_Half.h`, `../llvm-libc-types/Elf32_Lword.h`, `../llvm-libc-types/Elf32_Nhdr.h`, `../llvm-libc-types/Elf32_Off.h`, `../llvm-libc-types/Elf32_Phdr.h`, `../llvm-libc-types/Elf32_Rel.h`, and 25 more. Conditional compilation keys visible in the file include `__LP64__`.

## Integration Points

HdrGen YAML specs and public headers include this file to expose standard/POSIX constants without duplicating values in every generated header. Platform subdirectories override or fill in the generic wrappers for the selected target OS.

## Risks

Macro values are ABI-visible and often must match compiler builtins, Linux UAPI values, POSIX constants, or UEFI calling conventions exactly. Function-like macros also risk double evaluation or type assumptions if changed casually.

## Test/Build Signals

Build signals are successful preprocessing on supported targets and absence of duplicate macro redefinition warnings. Test signals include compile-time assertions for representative values, public-header include tests, and platform matrix builds for conditional branches.
