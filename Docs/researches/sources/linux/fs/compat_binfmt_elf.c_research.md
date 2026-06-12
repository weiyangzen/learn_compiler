# Research: sources/linux/fs/compat_binfmt_elf.c

## Purpose
This file builds the native ELF loader/core-dump implementation a second time for a 32-bit compatibility ABI in a 64-bit kernel. It does so by redefining ELF types, note structures, architecture hooks, and local symbol names before including `binfmt_elf.c`.

## Important APIs/Data Structures
- `ELF_COMPAT` and `ELF_CLASS = ELFCLASS32` select compat behavior.
- ELF layout aliases map `elfhdr`, `elf_phdr`, `elf_shdr`, `elf_note`, and `elf_addr_t` to 32-bit types.
- Core note aliases map user-visible types to compat variants such as `compat_siginfo_t`, `compat_elf_prstatus`, and `compat_elf_prpsinfo`.
- Symbol aliases rename local `binfmt_elf.c` definitions to `compat_*` names.

## Control Flow
There is no standalone runtime control flow in this file. Preprocessor setup occurs first, optional architecture-provided compat macros override native hooks, and then `#include "binfmt_elf.c"` compiles the shared ELF implementation with the compat definitions in scope.

## Dependencies
It depends on `<linux/elfcore-compat.h>`, architecture definitions from `asm/elf.h`, compat time and siginfo types, and the implementation body in `binfmt_elf.c`.

## Integration Points
The generated compat ELF binary format registers separately from native ELF via renamed init/exit symbols. Architecture code can provide compat platform strings, hwcaps, personality setup, thread start, dynamic base, additional pages, and read-implies-exec decisions.

## Risks
This pattern is preprocessor-heavy: missing or mismatched compat architecture macros can silently reuse native behavior when the ABI needs different handling. Any change in `binfmt_elf.c` that introduces new ABI-sensitive types or static symbols may require another alias here. Core-dump note layout must remain exactly compatible with 32-bit user tooling.

## Test/Build Signals
Build signals come from architectures enabling 32-bit ELF compatibility. Runtime tests should execute compat ELF binaries, inspect aux vectors and platform/hwcap values, and generate compat core dumps consumed by 32-bit-aware debuggers.
