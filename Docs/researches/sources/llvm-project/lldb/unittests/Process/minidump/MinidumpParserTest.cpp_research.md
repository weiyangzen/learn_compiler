# Research: sources/llvm-project/lldb/unittests/Process/minidump/MinidumpParserTest.cpp

## Purpose
This large unit test validates `MinidumpParser` behavior across synthetic YAML minidumps and real fixture dumps for stream validation, thread data, architecture detection, memory, modules, process IDs, and register contexts.

## Important APIs/Data Structures
The fixture owns `std::optional<MinidumpParser>` and `SubsystemRAII<FileSystem>`. Helpers load binary dumps with `GetInputFilePath` or convert minidump YAML through `llvm::yaml::convertYAML` into `DataBufferHeap`. Key types include `MinidumpParser`, `minidump::Thread`, `MinidumpContext_x86_32`, `MinidumpContext_x86_64`, `LinuxProcStatus`, `MinidumpMiscInfo`, `MemoryRegionInfo`, and `minidump::Range`.

## Control Flow
Tests create parsers from YAML or fixture dumps, then call parser accessors. Early tests cover duplicate stream rejection, thread list/context access, Linux and Windows architecture, misc info absence/presence, Linux `/proc/status` PID extraction, exception stream iteration, memory range lookup, memory reads, and memory-region construction from MemoryInfoList, MemoryList, Memory64List, and Linux maps. Later tests validate x86, x86_64, and WOW64 register context bytes, duplicate module filtering, executable mapping preference, separate-code layouts, and preservation of module order.

## Dependencies
Dependencies include the minidump plugin headers, x86 register context converters, `FileSystem`, `ArchSpec`, `DataExtractor`, `ObjectYAML`, LLVM YAML support, LLVM expected-error matchers, and GoogleTest/GoogleMock.

## Integration Points
The tests bridge LLVM YAML minidump object generation with LLDB's process-minidump parser and process utility register contexts. They also rely on runtime input dumps registered by the minidump CMake file.

## Risks
The test embeds large hex context payloads whose meaning is easy to break accidentally. It covers many parser paths but still uses selected examples rather than exhaustive minidump stream combinations. Fixture dumps must remain synchronized with expected PIDs and register values.

## Test/Build Signals
Passing tests signal that minidump creation, stream lookup, memory modeling, module filtering, OS/arch inference, and register context extraction remain compatible with LLDB expectations.
