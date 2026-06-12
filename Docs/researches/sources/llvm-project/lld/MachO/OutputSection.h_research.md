# Research: sources/llvm-project/lld/MachO/OutputSection.h

## Purpose
`OutputSection.h` defines the abstract base class for all final Mach-O sections emitted by the linker. It captures common layout state, section header fields, boundary-symbol lists, ordering metadata, and the virtual interface that concrete output sections implement.

## Important APIs/Data Structures
- `OutputSection::Kind` distinguishes concatenated, synthetic, and text-like section kinds.
- `UnspecifiedInputOrder` is the default ordering sentinel for sections that are not derived from input order, chosen below `INT_MAX` so zerofill ordering can still use the absolute end.
- Key virtual APIs are `getSize()`, `getFileSize()`, `isHidden()`, `isNeeded()`, `finalize()`, and `writeTo(uint8_t *)`.
- Shared layout/header fields include `addr`, `fileOff`, `align`, `flags`, `reserved1`, `reserved2`, `index`, `parent`, and `inputOrder`.
- `sectionStartSymbols` and `sectionEndSymbols` hold synthetic `Defined` symbols that must be assigned after final layout.

## Control Flow
Concrete sections are created with a kind and section name, collected under an `OutputSegment`, optionally finalized before address assignment, and written through `writeTo()`. Late layout code can call `assignAddressesToStartEndSymbols()` to patch boundary symbols once `addr` and size are stable.

## Dependencies
- Includes `Symbols.h` for `Defined` symbols.
- Includes LLVM support types: `StringRef`, `DenseMap`, and `TinyPtrVector`.
- Forward-declares `InputSection` and `OutputSegment` to represent links to input layout and parent segments without pulling in full definitions.

## Integration Points
- `OutputSegment` owns and sorts vectors of `OutputSection *`.
- Synthetic and concatenated sections inherit from this class and supply concrete size/finalization/write behavior.
- Boundary-symbol recovery in symbol handling records symbols here; layout resolves those symbols later.
- Mach-O section headers and link-edit metadata consume the common fields defined here.

## Risks
- `finalize()` has a documented sequential guarantee: implementations may depend on earlier sections having assigned addresses, so parallelizing it would be unsafe.
- `getFileSize()` defaults to `getSize()`; zerofill-like or hidden sections must override behavior when file bytes differ from virtual size.
- Misusing `isHidden()` versus `isNeeded()` can either omit only section headers or omit the full body.
- Ordering uses integer priorities with reserved sentinel values; new special orders must avoid conflicting with zerofill end placement.

## Test/Build Signals
- Compile-time coverage comes from all concrete output-section subclasses.
- Layout tests should verify section order, file offsets, VM sizes, and header omission for hidden/unneeded sections.
- Symbol tests should check `section$start$` and `section$end$` values for synthetic and concatenated output sections.
