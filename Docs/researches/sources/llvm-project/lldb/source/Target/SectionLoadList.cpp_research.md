# Research: sources/llvm-project/lldb/source/Target/SectionLoadList.cpp

## Purpose
`SectionLoadList.cpp` implements the bidirectional mapping between loaded sections and their runtime load addresses. It supports setting/unsetting section loads, resolving load addresses to section-offset addresses, copying snapshots, and dumping mappings.

## Important APIs and Data Structures
- `m_sect_to_addr` maps raw `Section *` keys to load addresses.
- `m_addr_to_sect` maps load addresses to `SectionSP` values.
- A recursive mutex protects both maps.
- Copy constructor and assignment copy both maps under locks.
- `GetSectionLoadAddress` returns the current load address for a section.
- `SetSectionLoadAddress` updates both maps and warns on conflicting section mappings when requested.
- `SetSectionUnloaded` overloads remove mappings by section and optionally by address.
- `ResolveLoadAddress` finds the containing top-level section and delegates to `Section::ResolveContainedAddress`.
- `Dump` prints address-to-section mappings.

## Control Flow
Setting a load address first validates that the section has a live module and nonzero size. Under lock, it updates or inserts the section-to-address entry, updates or inserts the address-to-section entry, optionally reports overlap warnings through the module, and removes any stale old address mapping. Unloading removes the matching section mapping and associated address mapping, or removes both a section and a supplied address independently. Resolving a load address uses `lower_bound` to find the nearest candidate section at or before the address, checks the offset against section byte size plus optional section-end allowance, and asks the section to resolve the deepest contained child.

## Dependencies
- `Module` and `Section` provide module ownership, warning reporting, size, names, and contained-address resolution.
- `Symbol`, `Block`, and `SymbolContext` are included for related address/symbol context use through section dumping or header dependencies.
- `LLDBLog`/`Log` provide dynamic-loader diagnostics.
- `Stream` and `Target` support dumps.

## Integration Points
- Dynamic loader plugins update section load addresses as modules are loaded, slid, or unloaded.
- `Target::ResolveLoadAddress` and memory/symbolication paths depend on this map to translate runtime addresses.
- `SectionLoadHistory` snapshots this class per stop id.
- Module warning reporting surfaces duplicate address mappings to users.

## Risks
- The TODO notes lack of support for the same section at multiple load addresses.
- `m_addr_to_sect` can only retain one section per load address; overlapping sections overwrite the previous address mapping after optional warning.
- Raw `Section *` keys require section object lifetime to outlive map entries or be removed on unload/module teardown.
- Removing an old address mapping unconditionally by address can be lossy if another overlapping section was intentionally mapped there.

## Test/Build Signals
- Tests should cover set/get, changing a section's load address, zero-sized section rejection, module-deleted rejection, unload by section/address, and overlap warnings.
- Address-resolution tests should include exact start, interior, section end with `allow_section_end`, child sections, and misses before/after mapped ranges.
- Snapshot tests through `SectionLoadHistory` should verify copy constructor and assignment preserve both maps.
