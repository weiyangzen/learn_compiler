# Research: sources/libunwind/src/elf32.c

## Purpose
Instantiates the generic ELF helper implementation for 32-bit targets.

## Important APIs/Data Structures
The file itself only includes `elf32.h` and `elfxx.c` when `UNW_REMOTE_ONLY` is not set. That inclusion pattern materializes 32-bit versions of helpers such as `_Uelf32_get_proc_name()` and `_Uelf32_find_section()`.

## Control Flow
There is no standalone runtime logic; all behavior comes from `elfxx.c` after preprocessor specialization with `UNW_ELF_CLASS == UNW_ELFCLASS32`.

## Dependencies
Depends on `elf32.h`, which sets the ELF-class macro, and on the generic implementation in `elfxx.c`.

## Integration Points
Used by local unwinding and any other code that needs 32-bit ELF symbol/debuglink helpers. `_UCD_get_proc_name()` can dispatch into these instantiations in 32-bit builds.

## Risks
Because the file is only a specialization shell, any build-configuration mismatch around `UNW_ELF_CLASS` or `UNW_REMOTE_ONLY` can silently remove required symbols.

## Test/Build Signals
Compilation on 32-bit-capable configurations is the main signal. Runtime tests overlap with symbol lookup and debuglink resolution on 32-bit ELF binaries.
