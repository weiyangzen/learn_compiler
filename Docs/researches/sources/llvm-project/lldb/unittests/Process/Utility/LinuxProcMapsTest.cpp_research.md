# Research: sources/llvm-project/lldb/unittests/Process/Utility/LinuxProcMapsTest.cpp

## Purpose
This parameterized test validates parsers for `/proc/{pid}/maps` and `/proc/{pid}/smaps` text into LLDB `MemoryRegionInfo` objects.

## Important APIs and Data Structures
Key APIs are `ParseLinuxMapRegions` and `ParseLinuxSMapRegions`. Data structures include `MemoryRegionInfo`, `MemoryRegionInfos`, `LinuxMapCallback`, `ConstString`, `eLazyBool*`, and helper `make_range`.

## Control Flow
The fixture installs a callback that either appends parsed regions or records an error string. Parameter sets feed maps/smaps text, expected region vectors, and expected errors. Maps cases cover malformed ranges and permissions, private/shared flags, names, and stop-on-error behavior. Smaps cases add `VmFlags`, memory tagging, shadow stack, protection keys, and property-line handling.

## Dependencies
Dependencies include process utility Linux proc maps support, LLDB memory region abstractions, status/error utilities, GoogleTest, and GoogleMock.

## Integration Points
The file protects Linux process memory-region discovery, especially features consumed by memory tagging and shadow-stack aware code.

## Risks
The parser expectations encode exact error strings. Kernel smaps formats can evolve, requiring new cases for added properties or flags.

## Test/Build Signals
Passing signals robust parsing of maps/smaps region permissions, sharing, names, memory-tag flags, shadow-stack flags, protection keys, and early error termination.
