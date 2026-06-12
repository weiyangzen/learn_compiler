# Research: sources/libunwind/src/elf64.c

## Purpose
Instantiates the generic ELF helper implementation for 64-bit targets.

## Important APIs/Data Structures
Like `elf32.c`, it includes `elf64.h` and `elfxx.c`, producing 64-bit specializations such as `_Uelf64_get_proc_name()` and `_Uelf64_load_debuglink()`.

## Control Flow
All behavior is inherited from `elfxx.c`; this file only controls build-time specialization and exclusion under `UNW_REMOTE_ONLY`.

## Dependencies
Depends on `elf64.h` and the shared implementation in `elfxx.c`.

## Integration Points
Feeds local and coredump symbol resolution in 64-bit builds and is the implementation path selected by `_UCD_get_proc_name()` when `UNW_ELF_CLASS` is 64.

## Risks
The main risks are build-configuration drift and duplicated generic code maintenance across width instantiations.

## Test/Build Signals
Compilation and symbol presence are the first signals. Runtime tests overlap with 64-bit symbol lookup, minidebuginfo extraction, and debuglink fallback behavior.
