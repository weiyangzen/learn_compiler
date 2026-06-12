# Research: sources/llvm-project/lld/MachO/OutputSection.cpp

## Purpose
`OutputSection.cpp` implements the small non-virtual behavior declared by `OutputSection.h`: translating section addresses into segment-relative offsets and resolving synthetic boundary symbols for section starts and ends.

## Important APIs/Data Structures
- `OutputSection::getSegmentOffset()` returns `addr - parent->addr`, relying on the section's parent `OutputSegment` having final address state.
- `OutputSection::assignAddressesToStartEndSymbols()` writes final section bounds into `Defined` symbols stored in `sectionStartSymbols` and `sectionEndSymbols`.
- The implementation depends on `OutputSection` state (`addr`, `getSize()`, `parent`) and mutates `Defined::value`.

## Control Flow
`getSegmentOffset()` is a direct arithmetic helper used after layout has assigned addresses. `assignAddressesToStartEndSymbols()` iterates start-symbol pointers first and assigns the section base address, then iterates end-symbol pointers and assigns `addr + getSize()`.

## Dependencies
- Includes `OutputSection.h` for the class declaration and symbol vectors.
- Includes `OutputSegment.h` because `parent->addr` is needed to compute segment-relative offsets.
- Uses `Defined` from the symbol model through the header.

## Integration Points
- Segment-relative offsets are used by code that emits Mach-O load-command data, binding/rebase streams, and chained fixup offsets.
- Boundary symbols are created by undefined-symbol recovery in symbol-table code and later resolved by this method once output layout is known.
- The virtual `getSize()` call lets concrete section classes provide correct end addresses without duplicating boundary-symbol logic.

## Risks
- `parent` must be non-null and address assignment must have occurred before `getSegmentOffset()` is used.
- Boundary symbols are represented as synthetic `Defined` symbols whose initial placeholder values must not be observed as final addresses before this pass.
- If a section's `getSize()` changes after boundary assignment, `section$end$` symbols become stale.

## Test/Build Signals
- Build coverage is straightforward because both methods are compiled into the Mach-O linker.
- Link tests should exercise `section$start$...` and `section$end$...` references and verify final symbol values.
- Tests for binding/rebase/fixup encodings indirectly validate `getSegmentOffset()` because malformed segment-relative offsets produce bad dyld metadata.
