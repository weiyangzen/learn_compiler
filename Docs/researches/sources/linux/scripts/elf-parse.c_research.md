# Research: sources/linux/scripts/elf-parse.c

## Purpose
`elf-parse.c` maps an ELF file and initializes a global accessor table that hides ELF32/ELF64 and little/big-endian differences. It is shared support for kernel host tools that need to inspect or patch ELF metadata.

## Important APIs/data structures
- `struct elf_funcs elf_parser` is the global dispatch table.
- `elf_map(fname, size, types)` maps and validates a file against accepted ELF types.
- `elf_unmap(addr, size)` releases the mapping.
- `elf_map_machine()` returns `e_machine`; `elf_map_long_size()` returns 4 or 8 based on ELF class.
- `map_file()` mmaps a regular file read/write with `MAP_SHARED`.

## Control flow
`elf_map()` maps the whole file, calls `elf_parse()`, and unmaps on validation failure. `elf_parse()` first selects endian readers/writers from `EI_DATA`, checks ELF magic/version and requested file type, then selects 32-bit or 64-bit field accessors from `EI_CLASS` and validates header sizes.

## Dependencies
The file depends on POSIX file/mmap APIs, `<elf.h>` through `elf-parse.h`, and endian helpers provided by `tools/be_byteshift.h` and `tools/le_byteshift.h`.

## Integration points
Consumers include this C file/header pair and then use the generic inline wrappers in `elf-parse.h` after `elf_map()` has initialized `elf_parser`.

## Risks
`elf_parser` is global mutable state, so simultaneously parsing different ELF formats in one process would be unsafe. The mapping is writable and shared, which is required for patchers but risky for read-only inspection. The parser validates headers but does not bounds-check all later section/symbol accesses for consumers.

## Test/build signals
Signals include successful parsing of ELF32/ELF64 and little/big-endian objects, rejection of unsupported types/classes/encodings, and clean unmapping after errors.
