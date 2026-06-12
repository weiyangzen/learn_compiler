# Research: sources/linux/scripts/mod/modpost.h

## Purpose
`modpost.h` defines shared host-side data structures, ELF abstraction macros, byte-order helpers, and function declarations for the `modpost` tool cluster.

## Important APIs/Data Structures
Key structs are `buffer`, `module_alias`, `module`, and `elf_info`. The header maps `Elf_*` types to 32-bit or 64-bit variants based on generated `KERNEL_ELFCLASS`. It declares `handle_moddevtable()`, `get_src_version()`, `symsearch_*()`, `sym_get_data()`, and logging helpers.

## Control Flow
It has inline helpers for section-index decoding and symbol-name validation, including support for `SHN_XINDEX` and mapping-symbol filtering.

## Dependencies
It depends on `<elf.h>`, generated `elfconfig.h`, list types, module symbol definitions, and host byte-swap functions.

## Integration Points
All `scripts/mod` C files include this header to share the same view of target ELF files and module metadata.

## Risks
Incorrect generated ELF config or endian conversion affects every consumer. The packed unaligned access helpers are critical when reading target object data on strict-alignment hosts.

## Test/Build Signals
Successful compilation of `modpost.o`, `file2alias.o`, `sumversion.o`, and `symsearch.o` against this header is the primary build signal.
