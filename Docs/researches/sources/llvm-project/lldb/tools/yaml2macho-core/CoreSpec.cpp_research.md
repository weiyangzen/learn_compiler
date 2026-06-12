# Research: sources/llvm-project/lldb/tools/yaml2macho-core/CoreSpec.cpp

## Purpose
Parses the YAML description of a synthetic Mach-O core file into the in-memory `CoreSpec` model used by the writer stages.

## Important APIs/data structures
Defines LLVM YAML traits for `RegisterNameAndValue`, `RegisterFlavor`, `RegisterSet`, `Thread`, `MemoryRegion`, `Binary`, `AddressableBits`, and `CoreSpec`. The public entry point is `from_yaml(char *buf, size_t len)`.

## Control flow
YAML mapping reads required CPU data, optional threads, memory regions, addressable bits, and binaries. CPU names are converted to Mach-O CPU type/subtype constants and determine word size. Memory regions infer their type and byte size from the first populated UInt8/UInt32/UInt64 field. Binary entries accept either virtual address or slide.

## Dependencies
Depends on `CoreSpec.h`, `llvm/Support/YAMLTraits.h`, and `llvm/BinaryFormat/MachO.h`. Error handling uses `fprintf` and `exit(1)` rather than LLVM `Error`.

## Integration points
Feeds `yaml2macho.cpp` with normalized data for thread, segment, LC_NOTE, and memory-payload writers. The CPU and word-size fields determine whether downstream writers emit 32-bit or 64-bit Mach-O records.

## Risks
Invalid or unrecognized CPU names abort the tool. Memory regions with multiple value arrays silently prefer UInt8 over UInt32 over UInt64, and empty regions do not get a type/size assignment. Binary parsing assumes at least one of address or slide is present and not `UINT64_MAX`.

## Test/build signals
Test/build signals are YAML parse success, expected exit-on-error behavior, and downstream correctness of generated Mach-O headers and load commands. Build requires LLVM YAML traits and Mach-O constants.
