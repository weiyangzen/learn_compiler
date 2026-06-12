# Research: sources/llvm-project/lld/wasm/OutputSegment.h

## Purpose
`OutputSegment.h` declares the wasm output data segment model. An output segment owns a list of input data chunks, aggregate alignment/size, virtual address placement, data-section header bytes, and flags controlling whether it is emitted into the binary.

## Important APIs/Data Structures
`OutputSegment` exposes `addInputSegment`, `finalizeInputSegments`, `requiredInBinary`, and `isTLS`. Fields include `name`, `isBss`, `index`, linking/init flags, section offset, alignment, `startVA`, `inputSegments`, aggregate `size`, and serialized segment `header`.

## Control Flow
Writer/layout code creates segments, adds input chunks, finalizes merge chunks and offsets, assigns virtual addresses and indices, then `DataSection` serializes required segments. `requiredInBinary()` omits BSS unless configuration requires emitting BSS segments, and `isTLS()` identifies the `.tdata` output segment.

## Dependencies
The header depends on `InputChunks`, lld diagnostics, and LLVM wasm object definitions. It also reads `ctx.emitBssSegments` through `requiredInBinary()`.

## Integration Points
`InputChunk` holds a pointer back to its `OutputSegment`. `DefinedData` address and segment-index methods depend on output segment fields. `OutputSections.cpp` writes data section entries from output segments. `Relocations.cpp` validates TLS relocations against output segment TLS state.

## Risks
Segment fields are filled across phases, so consumers must respect ordering. BSS omission affects file offsets but not logical memory layout. TLS detection is name-based in this interface, so naming conventions matter. Header serialization lives outside the class, requiring consistency with fields set here.

## Test/Build Signals
Tests should cover BSS omission/emission, TLS `.tdata` behavior, output segment indexing, virtual address assignment, input chunk offset calculation, and data-section serialization using `requiredInBinary()`.
