# Research: sources/llvm-project/lld/MachO/OutputSegment.h

## Purpose
`OutputSegment.h` defines the Mach-O output segment abstraction and canonical segment-name constants. Segments own ordered output sections and carry the Mach-O segment-command state needed by layout and load-command emission.

## Important APIs/Data Structures
- `segment_names` defines commonly used names: `__TEXT`, `__TEXT_EXEC`, `__DATA`, `__DATA_CONST`, `__DATA_DIRTY`, `__LINKEDIT`, `__PAGEZERO`, `__DWARF`, `__LLVM`, `__IMPORT`, and `__LD`.
- `OutputSegment` fields capture final file/VM layout (`fileOff`, `fileSize`, `addr`, `vmSize`), permissions (`maxProt`, `initProt`), flags, segment index, input order, name, and thunk need.
- `sections` is a private vector exposed through `getSections()`.
- `segmentStartSymbols` and `segmentEndSymbols` store synthetic symbols resolved after segment layout.
- Global APIs are `sortOutputSegments()`, `resetOutputSegments()`, and `getOrCreateOutputSegment(StringRef)`, plus the global `outputSegments` vector.

## Control Flow
Users add output sections to a segment, sort sections once all are known, assign start/end symbols after layout, and finally use the segment fields during load-command and byte emission. Global reset clears the accumulated segment state before another link setup.

## Dependencies
- Includes `OutputSection.h` and `Symbols.h`.
- Uses LLVM `StringRef` and `TinyPtrVector`.
- Forward-declares `InputSection` and `OutputSection` for ownership links.

## Integration Points
- `OutputSection::parent` points back to this class.
- Mach-O writer code consumes segment vectors to emit segment load commands and assign indices.
- Synthetic sections and symbol-boundary recovery use `getOrCreateOutputSegment()` to ensure a canonical segment object.
- Thunk generation can mark `needsThunks` when branch range handling is required for a segment.

## Risks
- `index` is a `uint8_t`; segment-count growth must remain compatible with Mach-O encodings that use segment indices.
- Address, size, and permission fields are public mutable state, so ordering of layout passes matters.
- Boundary symbols depend on `vmSize` being final, not merely on section sizes being known.
- Keeping `sections` private protects ordering discipline, but callers can still mutate pointed-to `OutputSection` objects directly.

## Test/Build Signals
- Build coverage comes from all Mach-O layout and writer code that references the segment abstraction.
- Tests should verify segment load-command fields, segment indices used in dyld bytecode/chained fixups, and start/end segment symbols.
- Repeated-link or unit-style tests should call paths that reset global segment state to catch stale `outputSegments` entries.
