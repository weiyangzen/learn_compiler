# Research: sources/libunwind/src/elfxx.h

## Purpose
Declares the width-generic ELF helper interface and provides inline helpers for mapping and validating ELF images.

## Important APIs/Data Structures
Declares `elf_w(get_proc_name)`, `elf_w(get_proc_name_in_image)`, `elf_w(find_section)`, and `elf_w(load_debuglink)`. It also defines the `ELF_W`, `Elf_W`, and `elf_w` macro family and inline helpers `elf_w(valid_object)` and `elf_map_image()`.

## Control Flow
Runtime logic is limited to the inline validator and mapper: `elf_map_image()` opens, stats, mmaps, validates, and returns a mapped `struct elf_image`.

## Dependencies
Depends on `libunwind_i.h`, `mmap`, `open`, `fstat`, and whichever width macro is selected by `elf32.h` or `elf64.h`.

## Integration Points
This header is the common declaration layer for all ELF-specialized code paths, including local unwinding, debug-frame loading, and coredump symbol lookup.

## Risks
Because the API is macro-generated, mismatched width selection can produce declaration/definition skew. Inline `elf_map_image()` also centralizes object validation, so mistakes here affect many call sites.

## Test/Build Signals
Compile-time consistency across 32-bit and 64-bit builds is critical. Runtime signals include successful mapping of valid ELF files and immediate rejection of width-mismatched or malformed objects.
