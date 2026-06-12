# Research: sources/llvm-project/lldb/source/Plugins/ObjectFile/Breakpad/ObjectFileBreakpad.h

## Purpose
This header declares the Breakpad object-file plugin interface.

## Important APIs/data structures
`ObjectFileBreakpad` derives from `ObjectFile`, declares plugin lifecycle functions, creation callbacks, module-spec discovery, RTTI support, and object-file protocol overrides. Stored state is `ArchSpec m_arch` and `UUID m_uuid`.

## Control flow
Instances are constructed privately after static creation parses architecture and UUID. LLDB then calls standard object-file methods for byte order, address size, sections, symtab parsing, type/strata, and UUID.

## Dependencies
The header depends on LLDB `ObjectFile`, `ArchSpec`, module/process/data-buffer types, and UUID support through included LLDB headers.

## Integration points
It plugs into `ObjectFile::FindPlugin` and `ObjectFile::GetModuleSpecifications`, representing Breakpad files as debug-info-only object files.

## Risks
`GetAddressClass` always returns invalid and `IsExecutable` always false, which is appropriate for debug-info text but limits use as a normal object file. Dependent modules and memory-backed creation are unsupported.

## Test/build signals
Compilation validates all object-file protocol overrides. Tests should verify reported architecture, UUID, type, strata, byte order, and section creation for representative Breakpad files.
