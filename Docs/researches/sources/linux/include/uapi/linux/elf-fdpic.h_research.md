# Research: sources/linux/include/uapi/linux/elf-fdpic.h

## Purpose
This header defines FDPIC ELF load-map structures for position-independent executable and library mappings on FDPIC-capable architectures.

## Important APIs/data structures
It defines `PT_GNU_STACK` relative to `PT_LOOS`, then declares 32-bit and 64-bit FDPIC segment descriptors. `struct elf32_fdpic_loadseg` and `struct elf64_fdpic_loadseg` record the actual core address, file virtual address, and memory size for a mapped segment. `struct elf32_fdpic_loadmap` and `struct elf64_fdpic_loadmap` contain a version, segment count, and flexible array of segment records. Both load-map versions are `0x0000`.

## Control flow
An FDPIC loader maps each ELF segment, records where it landed, and exposes the load map so runtime code, debuggers, or interpreters can translate between file VMAs and runtime addresses.

## Dependencies
The header includes `linux/elf.h` for ELF scalar types and program-header constants.

## Integration points
It integrates with FDPIC ELF binary loaders, dynamic linkers, interpreters, and debugging or core-file consumers on architectures that use FDPIC.

## Risks
The load maps use flexible arrays and version fields, so consumers must bounds-check `nsegs` and verify the version before walking records. The header redefines `PT_GNU_STACK`, which is also present in `elf.h`, so include ordering must be compatible with identical macro values.

## Test/build signals
Build tests should include this header after and before other ELF-related headers. Loader tests should construct load maps with multiple segments, validate address translation, and reject unsupported version values.
