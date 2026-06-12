# Research: sources/llvm-project/lldb/tools/yaml2macho-core/Utility.cpp

## Purpose
Provides low-level helpers for appending integer values to byte vectors used as Mach-O output buffers.

## Important APIs/data structures
Exports `add_uint64` and `add_uint32`, both taking a `std::vector<uint8_t> &` and appending the in-memory bytes of the integer.

## Control flow
Each function reinterprets the address of the integer as bytes and pushes 8 or 4 bytes into the destination vector in host byte order.

## Dependencies
Depends on `Utility.h` and `CoreSpec.h`; the latter is included but not directly used by the function bodies.

## Integration points
Used by all yaml2macho-core writer modules to serialize Mach-O headers, load commands, payload sizes, register values, and memory words.

## Risks
The host-byte-order approach is simple but assumes output endianness matches the host. There is no explicit endian conversion or overflow handling for callers that have already narrowed values.

## Test/build signals
Build signal is successful linkage into `yaml2macho-core`. Runtime signals are byte-for-byte generated Mach-O structures; endian-sensitive tests would catch portability issues.
