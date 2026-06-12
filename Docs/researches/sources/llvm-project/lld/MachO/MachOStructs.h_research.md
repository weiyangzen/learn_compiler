# Research: sources/llvm-project/lld/MachO/MachOStructs.h

## Purpose
`MachOStructs.h` defines small Mach-O file-format structures using LLVM endian wrapper types. These definitions let lld read and write on-disk records without relying on host endianness or potentially incompatible struct declarations from generic Mach-O headers.

## Important APIs/Data Structures
The file declares `lld::structs::nlist_64`, `lld::structs::nlist`, and `lld::structs::entry_point_command`. The symbol table records use `ulittle32_t`, `ulittle16_t`, and `ulittle64_t` wrappers for little-endian fields, plus raw `uint8_t` fields for one-byte values. `entry_point_command` models `LC_MAIN` fields: command, command size, entry offset, and stack size.

## Control Flow
There is no runtime control flow in this header. It is a pure data declaration layer for format-compatible structs.

## Dependencies
The only explicit dependency is `llvm/Support/Endian.h`. Consumers supply the context for interpreting these structs as Mach-O records.

## Integration Points
`InputFiles.h` includes this header, making these definitions available to Mach-O parsing and writing code. Any code that needs endian-safe symbol table or entry-point load-command records can use these definitions instead of raw host-endian structs.

## Risks
The structures must match Mach-O on-disk layout exactly. Adding fields, changing wrapper types, or introducing padding assumptions could corrupt parsing or serialization. The file only defines a few structures, so consumers still depend on other Mach-O declarations for most load commands.

## Test/Build Signals
Compile tests catch missing names, but meaningful validation should include object parsing/writing tests that compare symbol table and entry-point bytes. Static size/layout assertions in consumers would be useful if not already present. No build or tests were run for this research report.
