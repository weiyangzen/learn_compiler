# Research: sources/libunwind/src/os-hpux.c

## Purpose
- This file exists to locate ELF images and executable paths using HP-UX loader metadata.
- Within the listed subset, it is one of the concrete translation units that bind libunwind’s generic cursor/DWARF machinery to a specific architecture, OS backend, or support subsystem.

## Important APIs/Data Structures
- Function surface: `tdep_get_exe_image_path`.
- Important data structures/types mentioned here: `struct elf_image`, `struct load_module_desc`, `unw_word_t`.
- Direct includes: `<dlfcn.h>`, `<string.h>`, `<unistd.h>`, `"libunwind_i.h"`, `"elf64.h"`.

## Control Flow
- `tdep_get_exe_image_path` is mostly self-contained.
- In-file maintenance notes: `XXX fix me?`, `XXX`.

## Dependencies
- Compile-time dependencies come from `<dlfcn.h>`, `<string.h>`, `<unistd.h>`, `"libunwind_i.h"`, `"elf64.h"`.

## Integration Points
- Public or externally reachable entry points in this file: `tdep_get_exe_image_path`.

## Risks
- The source carries an explicit maintenance warning: `XXX fix me?`.
- The source carries an explicit maintenance warning: `XXX`.

## Test/Build Signals
- Build signal: the file is exercised mainly by successful compilation and linkage of the relevant backend or OS-specific libunwind variant.
- Compile-time behavior changes under `UNW_REMOTE_ONLY`/`UNW_LOCAL_ONLY`, so both mode combinations matter when validating this path.

