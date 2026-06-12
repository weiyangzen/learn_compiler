# Research: sources/llvm-project/lldb/source/Breakpoint/BreakpointResolverAddress.cpp

## Purpose

`BreakpointResolverAddress.cpp` implements breakpoints specified by address. It supports raw offsets, section-relative addresses, optional module names for relocation, serialization, and re-resolution when load addresses change.

## Important APIs and Data Structures

- `BreakpointResolverAddress` stores `m_addr`, `m_resolved_addr`, and optional `m_module_filespec`.
- APIs include constructors, `CreateFromStructuredData()`, `SerializeToStructuredData()`, `ResolveBreakpoint()`, `ResolveBreakpointInModules()`, `SearchCallback()`, `GetDepth()`, `GetDescription()`, and `CopyForBreakpoint()`.

## Control Flow

Serialization writes the address offset and module path when known. Deserialization rebuilds an `Address` from the offset and optional module spec. Resolution only re-searches when the address is section-relative, module-qualified, or the breakpoint has no locations. The search callback optionally resolves a raw module offset to a loaded module file address, creates the first location, or re-resolves the existing location's site when its load address changed.

## Dependencies

The file depends on `BreakpointResolverAddress`, `BreakpointLocation`, `Module`, `Section`, `Target`, `Process`, `ModuleSpec`, search filters, structured data, and logging/stream utilities.

## Integration Points

Address resolvers are used by target and command breakpoint APIs for absolute or module-relative address breakpoints. They integrate with target images for module lookup and process breakpoint sites through the created location.

## Risks

Raw addresses without sections cannot be reliably re-resolved across reruns unless module information is available. Module lookup failure stops the search without creating a location. Existing locations are assumed to be at index zero. Load-address changes require clearing and resolving the breakpoint site correctly.

## Test/Build Signals

Build signals include resolver address compilation with target/module APIs. Runtime signals include raw address breakpoints, module-relative address breakpoints, serialization/deserialization, reload/rerun re-resolution, filter rejection, and location site refresh when load addresses change.
