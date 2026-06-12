# Research: sources/libunwind/src/elfxx.c

## Purpose
Implements the shared ELF utility layer used for symbol-name lookup, section discovery, debuglink following, and optional `.gnu_debugdata` extraction.

## Important APIs/Data Structures
Key exported helpers are `elf_w(get_proc_name_in_image)`, `elf_w(get_proc_name)`, `elf_w(find_section)`, and `elf_w(load_debuglink)`. Important internal routines are `section_table`, `string_table`, `lookup_symbol`, `get_load_offset`, and `extract_minidebuginfo`. Main data structure is `struct elf_image`.

## Control Flow
The code validates mapped ELF images, walks section headers and symbol tables, computes relocation-adjusted load offsets, and searches for the closest function symbol to a target IP. If a `.gnu_debugdata` section exists and liblzma support is enabled, it decompresses the embedded mini-debug image and retries symbol lookup there. `load_debuglink()` optionally remaps `ei` to a separate debug file using `.gnu_debuglink` search paths.

## Dependencies
Depends on `libunwind_i.h`, system ELF headers, `mmap`, and optional `liblzma`. The generated symbol names depend on macro specialization from `elfxx.h`.

## Integration Points
Used by local proc-name lookup, coredump proc-name lookup, debug-frame loading, and coredump ELF-image validation paths. `_UPT_elf.c` also compiles a separate copy into the coredump library.

## Risks
This code combines file mapping, section parsing, decompression, and path rewriting, so malformed ELF or debug data can expose many failure paths. Debuglink search logic also assumes standard filesystem layouts.

## Test/Build Signals
Good coverage includes plain symbol lookup, separate debug files, `.gnu_debugdata` handling when `HAVE_LZMA` is enabled, and rejection of malformed section bounds.
