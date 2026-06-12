# Research: sources/llvm-project/lldb/include/lldb/Breakpoint/BreakpointResolverAddress.h

## Purpose
Declares the resolver for address breakpoints. It sets a breakpoint at a specific `Address`, optionally resolving a raw offset within a named module as modules load.

## Important APIs/Data Structures
`BreakpointResolverAddress` derives from `BreakpointResolver`. It stores `Address m_addr`, `lldb::addr_t m_resolved_addr`, and optional `FileSpec m_module_filespec`. APIs include constructors, structured-data creation/serialization, target/module resolution overrides, `SearchCallback`, `GetDepth`, description/dump, `classof`, and `CopyForBreakpoint`.

## Control Flow
Resolution either directly adds the known section-offset address or waits/scans for the requested module to convert an offset into a section-backed address. Search callbacks add the resolved address as a breakpoint location.

## Dependencies
Depends on `BreakpointResolver`, `ModuleSpec`, `Address`, `FileSpec`, `ModuleList`, `SearchFilter`, and `StructuredData`.

## Integration Points
Used by target APIs and commands that set breakpoints by load/file address. It feeds `Breakpoint::AddLocation` through the base resolver path and participates in breakpoint serialization.

## Risks
Raw addresses can be ambiguous until module load state is known. `m_resolved_addr` must track current load resolution accurately across reloads, and module file-spec matching must avoid binding to the wrong image.

## Test/Build Signals
Address breakpoint tests, pending breakpoint tests for unloaded modules, module reload tests, and serialized address breakpoint tests validate this resolver.
