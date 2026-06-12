# Research: sources/libunwind/src/os-qnx.c

## Purpose
- This file exists to locate local ELF images on QNX via `dl_iterate_phdr()` with explicit remote limitations.
- Within the listed subset, it is one of the concrete translation units that bind libunwind’s generic cursor/DWARF machinery to a specific architecture, OS backend, or support subsystem.

## Important APIs/Data Structures
- Function surface: `callback`, `tdep_get_exe_image_path`.
- Important data structures/types mentioned here: `struct cb_info`, `struct dl_phdr_info`, `struct elf_image`, `unw_word_t`.
- Direct includes: `<string.h>`, `"libunwind_i.h"`.

## Control Flow
- `callback` is mostly self-contained and uses if x1, for x1.
- `tdep_get_exe_image_path` is mostly self-contained.
- In-file maintenance notes: `XXX`.

## Dependencies
- Compile-time dependencies come from `<string.h>`, `"libunwind_i.h"`.

## Integration Points
- Public or externally reachable entry points in this file: `callback`, `tdep_get_exe_image_path`.

## Risks
- The source carries an explicit maintenance warning: `XXX`.

## Test/Build Signals
- Build signal: the file is exercised mainly by successful compilation and linkage of the relevant backend or OS-specific libunwind variant.
- Compile-time behavior changes under `UNW_REMOTE_ONLY`/`UNW_LOCAL_ONLY`, so both mode combinations matter when validating this path.

