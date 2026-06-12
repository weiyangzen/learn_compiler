# Research: sources/llvm-project/lld/MachO/OutputSegment.cpp

## Purpose
`OutputSegment.cpp` implements Mach-O output segment creation, protection defaults, section insertion, section/segment sorting, configured segment renaming, section alignment overrides, and segment boundary-symbol assignment.

## Important APIs/Data Structures
- `initProt()` and `maxProt()` derive VM protections from `config->segmentProtections` or defaults for `__TEXT`, `__PAGEZERO`, `__LINKEDIT`, and writable data segments.
- `flags()` marks `__DATA_CONST` with `SG_READ_ONLY`.
- `OutputSegment::addOutputSection()` links sections to their parent, updates segment input order, and applies matching `config->sectionAlignments`.
- `segmentOrder()` gives fixed relative placement to `__PAGEZERO`, `__TEXT`, `__DATA_CONST`, `__DATA`, `__LLVM`, and `__LINKEDIT`, with other segments ordered by input order.
- `sectionOrder()` encodes Mach-O-specific ordering inside `__TEXT`, data segments, and `__LINKEDIT`.
- `outputSegments` and the static `nameToOutputSegment` map provide global segment collection and lookup.

## Control Flow
New sections are attached with `addOutputSection()`. Before final layout, `sortOutputSections()` stable-sorts each segment using `sectionOrder()`, and `sortOutputSegments()` stable-sorts all segments using `segmentOrder()`. `getOrCreateOutputSegment()` first applies configured renaming, reuses existing segments by name, or allocates a new segment with default protections and flags.

## Dependencies
- Includes `OutputSegment.h`, `ConcatOutputSection.h`, `InputSection.h`, `Sections.h`, `Symbols.h`, and `SyntheticSections.h`.
- Uses `Config` state indirectly through `config`, especially segment protections, renames, and section alignments.
- Uses Mach-O constants such as `VM_PROT_READ`, `VM_PROT_EXECUTE`, `SG_READ_ONLY`, `S_ZEROFILL`, and thread-local section types.
- Uses `sections::isCodeSection()` to keep code sections contiguous in `__TEXT`.

## Integration Points
- Writer/layout code relies on `outputSegments` ordering to emit load commands and assign file/VM addresses.
- Synthetic and concatenated output sections call `getOrCreateOutputSegment()` through their creation path.
- Symbol-table boundary recovery creates segments on demand for `segment$start$` and `segment$end$` symbols.
- Link-edit synthetic sections depend on the `__LINKEDIT` ordering table to produce dyld-consumable metadata order.

## Risks
- Segment and section order encode loader assumptions: `__LINKEDIT` must remain last, zerofill must remain at segment tails, and `__TEXT,__header` must precede real code.
- The code asserts that i386 has different `maxProt` needs and is not handled by the generic path.
- Segment renaming occurs before map lookup; careless renames can merge segments that were originally distinct.
- `inputOrder` is updated by minimum section order, so incorrect section input ordering can affect otherwise unspecified segment placement.

## Test/Build Signals
- Layout tests should inspect segment order, section order, VM protections, segment flags, and alignment overrides.
- Tests should cover `-rename_segment`, `-sectalign`, custom `-segprot`, TLV ordering, zerofill ordering, and link-edit section order.
- Boundary-symbol tests for `segment$start$...` and `segment$end$...` exercise segment symbol assignment.
