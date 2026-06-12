# Research: sources/llvm-project/lldb/source/Plugins/ObjectContainer/Universal-Mach-O/ObjectContainerUniversalMachO.h

## Purpose
This header declares LLDB's universal Mach-O object-container plugin and architecture-slice representation.

## Important APIs/data structures
The class exposes plugin lifecycle methods, `CreateInstance`, `GetModuleSpecifications`, `MagicBytesMatch`, `ParseHeader`, `GetNumArchitectures`, `GetArchitectureAtIndex`, and `GetObjectFile`. The nested `FatArch` wrapper normalizes `fat_arch` and `fat_arch_64` access through `GetCPUType`, `GetCPUSubType`, `GetOffset`, `GetSize`, and `GetAlign`.

## Control flow
After construction, `ParseHeader` fills `m_header` and `m_fat_archs`. Callers enumerate architectures or request an object file, which selects a stored slice and delegates to object-file discovery.

## Dependencies
The header depends on LLDB `ObjectContainer`, `FileSpec`, and `SafeMachO` definitions.

## Integration points
It forms the public interface for the Mach-O fat-container plugin and is consumed by LLDB's plugin manager and object-file dispatch path.

## Risks
The `FatArch` union stores const architecture records and a fat64 flag, so callers must use wrapper accessors rather than assuming one layout. Header count and vector size must remain aligned after parsing to avoid out-of-range architecture lookups.

## Test/build signals
Compilation verifies override compatibility. Functional tests should check architecture enumeration and correct slice offsets/sizes for both 32-bit and 64-bit fat headers.
