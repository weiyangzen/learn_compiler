# Research: sources/llvm-project/lldb/tools/yaml2macho-core/MemoryWriter.h

## Purpose
Declares the memory-region serialization API for Mach-O core generation.

## Important APIs/data structures
The public APIs are `create_lc_segment_cmd` for load-command bytes and `create_memory_bytes` for the corresponding file payload.

## Control flow
The header contains declarations only; callers provide the `CoreSpec`, one `MemoryRegion`, and mutable output vectors.

## Dependencies
Depends on `CoreSpec.h` and C++ vectors.

## Integration points
Integrated by the main YAML-to-core writer to emit one segment command and one aligned payload area per memory region.

## Risks
The API does not return status and assumes the `MemoryRegion` is internally consistent. Offset and alignment policy are external to this header.

## Test/build signals
Build signal is successful inclusion by `yaml2macho.cpp`; runtime signal is the presence of valid Mach-O segment records and memory bytes.
