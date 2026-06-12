# Research: sources/libunwind/src/os-linux.c

## Purpose
- This file exists to locate ELF images and executable paths using Linux `/proc` mappings and process roots.
- Within the listed subset, it is one of the concrete translation units that bind libunwind’s generic cursor/DWARF machinery to a specific architecture, OS backend, or support subsystem.

## Important APIs/Data Structures
- Function surface: `tdep_get_exe_image_path`.
- Important data structures/types mentioned here: `struct elf_image`, `struct map_iterator`, `struct stat`, `unw_word_t`.
- Notable macros/constants: `FULL_PATH_BUFF_SZ`.
- Direct includes: `<limits.h>`, `<stdio.h>`, `<sys/stat.h>`, `<string.h>`, `<stdlib.h>`, `<assert.h>`.

## Control Flow
- `tdep_get_exe_image_path` coordinates `strcpy`.

## Dependencies
- Compile-time dependencies come from `<limits.h>`, `<stdio.h>`, `<sys/stat.h>`, `<string.h>`, `<stdlib.h>`, `<assert.h>`, `"libunwind_i.h"`, `"os-linux.h"`.
- Runtime helper dependencies visible in this file include `strcpy`.

## Integration Points
- Public or externally reachable entry points in this file: `tdep_get_exe_image_path`.

## Risks
- The code is thin and mostly delegates elsewhere, so its main risk is behavioral drift when paired helpers or accessors change without corresponding updates here.

## Test/Build Signals
- Build signal: the file is exercised mainly by successful compilation and linkage of the relevant backend or OS-specific libunwind variant.
- Compile-time behavior changes under `UNW_REMOTE_ONLY`/`UNW_LOCAL_ONLY`, so both mode combinations matter when validating this path.

