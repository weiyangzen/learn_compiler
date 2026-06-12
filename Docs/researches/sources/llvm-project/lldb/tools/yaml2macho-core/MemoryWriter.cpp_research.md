# Research: sources/llvm-project/lldb/tools/yaml2macho-core/MemoryWriter.cpp

## Purpose
Emits Mach-O segment load commands and raw memory payload bytes for memory regions described in YAML.

## Important APIs/data structures
Exports `create_lc_segment_cmd` and `create_memory_bytes`. It consumes `CoreSpec::wordsize`, `MemoryRegion::addr`, `size`, `type`, and the typed byte/word vectors. It uses Mach-O `LC_SEGMENT`, `LC_SEGMENT_64`, `segment_command`, and `segment_command_64` constants.

## Control flow
`create_lc_segment_cmd` switches on word size, appends a 32-bit or 64-bit segment command with blank segment name, VM/file sizes, protections, zero sections, and flags. `create_memory_bytes` copies UInt8 data directly or serializes UInt32/UInt64 entries with utility byte appenders.

## Dependencies
Depends on `MemoryWriter.h`, `CoreSpec.h`, `Utility.h`, and LLVM Mach-O format definitions.

## Integration points
Called by `yaml2macho.cpp` during load-command sizing, final command generation with real file offsets, and final payload writing.

## Risks
32-bit output truncates addresses and file offsets through `add_uint32`; oversized inputs are not diagnosed. Utility serialization follows host byte order, so generated output assumes the host order matches the intended Mach-O encoding. Region type/size must already be normalized by YAML parsing.

## Test/build signals
Signals are valid segment command sizes, correct payload alignment handled by the caller, and byte-for-byte memory contents in generated core files.
