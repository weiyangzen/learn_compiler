# Research: sources/llvm-project/lldb/tools/yaml2macho-core/CoreSpec.h

## Purpose
Declares the central data model for `yaml2macho-core`: CPU metadata, threads/registers, memory regions, addressability metadata, and loaded binary notes.

## Important APIs/data structures
Important structures are `RegisterNameAndValue`, `RegisterSet`, `Thread`, `MemoryRegion`, `AddressableBits`, `Binary`, and `CoreSpec`. Important enums are `RegisterFlavor` and `MemoryType`. The parser API is `CoreSpec from_yaml(char *buf, size_t len)`.

## Control flow
The header has no runtime control flow beyond the `CoreSpec` default constructor initializing CPU type, subtype, and word size to zero. It defines fields that writer modules later consume directly.

## Dependencies
Depends only on C++ standard headers for fixed-width integers, optional values, strings, and vectors. The corresponding implementation supplies YAML and Mach-O knowledge.

## Integration points
Integrated by every writer in this tool: thread generation consumes `threads`, segment generation consumes `memory_regions`, LC_NOTE generation consumes `binaries` and `addressable_bits`, and main output generation consumes CPU metadata.

## Risks
Because structures are simple public aggregates, invariants are enforced only by `CoreSpec.cpp` and later writer assumptions. Missing default initialization for some aggregate fields can matter if parser paths leave them unset.

## Test/build signals
Build signal is successful inclusion by all yaml2macho-core translation units. Runtime test signals appear indirectly through parsing and output generation tests.
