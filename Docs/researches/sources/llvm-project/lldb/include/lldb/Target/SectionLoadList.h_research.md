# Research: sources/llvm-project/lldb/include/lldb/Target/SectionLoadList.h

## Purpose
`SectionLoadList.h` stores the mapping between loaded section addresses and section objects for one process state. It supports bidirectional lookup, load address resolution to section/offset addresses, loading, unloading, dumping, and thread-safe clearing.

## Important APIs/Data Structures
`SectionLoadList` maintains `m_addr_to_sect`, a `std::map<addr_t, SectionSP>` ordered by load address, and `m_sect_to_addr`, a `DenseMap<const Section *, addr_t>` for section-to-address lookup. A recursive mutex protects both maps.

Public APIs include copy constructor/assignment, `IsEmpty`, `Clear`, `GetSectionLoadAddress`, `ResolveLoadAddress`, `SetSectionLoadAddress`, two `SetSectionUnloaded` overloads, and `Dump`.

## Control Flow
Loading a section records both address-to-section and section-to-address entries. Resolving a load address searches the ordered address map to find the containing section and fills an `Address`. Unloading removes either a specific section instance at an old address or all instances of a section.

## Dependencies
The header depends on `Section`, LLDB public declarations, `llvm::DenseMap`, STL map, and recursive mutex.

## Integration Points
`SectionLoadHistory` owns historical snapshots of `SectionLoadList`. Target/process symbolication, breakpoints, module load handling, and stack-frame address conversion rely on this mapping.

## Risks
Multiple loaded instances of the same section require careful unload-by-address behavior. The section-to-address dense map can only represent one address per section pointer, so multiple-instance handling must be coordinated with the address map. Locking must cover copy/assignment and lookup to avoid inconsistent maps.

## Test/Build Signals
Tests should cover setting load addresses, duplicate/multiple loads, section-to-address lookup, load-address resolution at boundaries, section-end allowance, specific unload by address, unload-all behavior, copy/assignment consistency, clearing, and dump output.
