# Research: sources/llvm-project/lld/COFF/Writer.h

## Purpose
Declares the COFF writer entry point and the lightweight section containers used while forming PE output sections.

## Important APIs/Data Structures
`pageSize` is fixed at 4096 for base relocation page grouping. `writeResult(COFFLinkerContext &ctx)` is the public output-generation entry. `PartialSection` groups chunks by raw section name and characteristics before final output-section collation. `OutputSection` owns a PE section name, `coff_section` header, final chunks, original chunks for thunk retries, contributing partial sections, section index, and string-table offset for long names.

`OutputSection` methods add or prepend chunks, merge another section, set permissions, report RVA/file offset/virtual/raw sizes, write a section header, record contributing partial sections, and split ARM64EC chunks.

## Control Flow
The writer implementation creates many `PartialSection` objects from input chunk section names, maps them into `OutputSection` objects, lays out chunks to assign RVAs and file offsets, then writes headers and section contents using the public methods declared here.

## Dependencies
The header depends on COFF chunks, LLVM string refs, LLVM object COFF types, and standard integer/vector/chrono headers.

## Integration Points
`Writer.cpp` implements all methods. Other COFF components can call `writeResult` after symbol resolution and input processing. Chunks receive output-section placement through `OutputSection` layout and context mapping.

## Risks
`OutputSection` exposes mutable vectors and headers, so invariants are maintained by writer ordering rather than encapsulation. `sectionIndex` is one-based and must be assigned after empty-section removal. Long section-name string table offsets are only meaningful after symbol/string table creation.

## Test/Build Signals
PE section-layout tests, `/merge`, `/section`, long section-name tests, and ARM64EC chunk ordering validate this API. Build failures would surface when `Chunk` or LLVM COFF section definitions change.
