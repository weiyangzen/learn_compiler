# Research: sources/llvm-project/lld/MachO/SectionPriorities.h

## Purpose
`SectionPriorities.h` declares `PriorityBuilder`, the Mach-O component responsible for deriving ordering priorities for input sections and cstring pieces from order files, call graph profiles, and related optimization inputs.

## Important APIs/Data Structures
- `SectionPair` is a pair of input sections used as a call-graph edge key.
- `PriorityBuilder::extractCallGraphProfile()` aggregates weighted section-to-section call graph edges from input objects.
- `PriorityBuilder::parseOrderFile()` loads symbol and cstring literal priorities into builder state.
- `PriorityBuilder::forEachStringPiece()` iterates live cstring pieces in either order-file priority or input order.
- `PriorityBuilder::buildInputSectionPriorities()` returns the final section-priority map.
- Private `SymbolPriorityEntry` stores generic and object-file-specific priorities and exposes `setPriority()`/`getPriority()`.
- `cStringEntryPrefix` is `CSTR;`, the marker for cstring hash entries in order files.
- The global `priorityBuilder` is the shared builder used by layout and synthetic cstring sections.

## Control Flow
The intended sequencing is parse order file first, extract call graph profile next, then build section priorities once input sections and symbols are known. Cstring sections use the same builder during finalization to visit string pieces in the selected order.

## Dependencies
- Includes `InputSection.h` for `InputSection`, `CStringInputSection`, and `StringPiece` types.
- Uses LLVM `DenseMap` and `MapVector`.
- Refers to `InputFile` and `Defined` through method signatures and private helper declarations.

## Integration Points
- Driver/configuration code triggers order-file parsing and profile extraction.
- Concat section layout consumes `buildInputSectionPriorities()` output.
- CString and deduplicated-cstring synthetic sections call `forEachStringPiece()` to determine literal layout.
- Call graph data comes from object-file metadata and is represented as section pairs.

## Risks
- The class holds mutable state across parsing and extraction; it must not be reused without reset in a repeated-link context unless all maps are cleared elsewhere.
- `parseOrderFile()` asserts that the call graph profile has not already been processed, so pass ordering is significant.
- Cstring priority handling depends on consistent 31-bit hashes between input parsing and order-file entries.
- The callback-based `forEachStringPiece()` gives callers direct mutable access to `StringPiece`, so caller behavior determines final offset correctness.

## Test/Build Signals
- Header-level build coverage comes from users of `priorityBuilder`.
- Tests should verify pass ordering: order-file parsing before call-graph extraction.
- CString and section-order regression tests are the most direct behavioral signals for this API.
