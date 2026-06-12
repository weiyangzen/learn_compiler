# Research: sources/llvm-project/flang/lib/Parser/provenance.cpp

## Purpose

`provenance.cpp` implements source provenance mapping for Flang parser diagnostics and cooked-source lookup. It tracks how raw source files, included files, macro expansions, and compiler-inserted text map into a single provenance address space and how cooked-source offsets map back to user-visible source locations.

## Important APIs and Data Structures

- `ProvenanceRangeToOffsetMappings` maps source provenance ranges back to cooked-source offsets.
- `OffsetToProvenanceMappings` maps cooked offsets to contiguous provenance ranges and can invert mappings against source files.
- `AllSources` owns source files, search paths, origins, macro expansions, compiler insertions, source lookup, and diagnostic emission.
- `AllSources::Origin` variants represent `Inclusion`, `Macro`, and `CompilerInsertion`.
- `CookedSource` buffers prescanned text with provenance mappings and can marshal into stable data.
- `AllCookedSources` registers cooked sources and resolves `CharBlock` ranges across them.

## Control Flow

Source files are opened or read into `AllSources`, assigned contiguous provenance ranges, and represented by `Origin` records. Includes and macro expansions append new ranges whose `replaces` field points back to the include line or macro use. The prescanner appends cooked text and provenance mappings to `CookedSource`; `Marshal()` finalizes buffered data and registers it with `AllCookedSources`.

Diagnostics call `AllSources::EmitMessage()`, which maps a provenance range to an origin, prints source file/line/column, optionally echoes source text with carets, and recursively reports include or macro expansion context. Cooked-source queries invert offset mappings to recover original source ranges or find cooked text for a provenance range.

## Dependencies

The implementation depends on `provenance.h`, common visitor utilities, LLVM raw streams, source files, and standard containers. It collaborates with source loading, prescanning, preprocessing, token sequences, and diagnostic message emission.

## Integration Points

All parser diagnostics depend on this layer for meaningful locations. `Prescanner` uses `AllSources` for included files, macro replacements, compiler insertions, and raw source access. `TokenSequence` stores `OffsetToProvenanceMappings`, and `CookedSource` makes those mappings available to later parse-tree source tracking and diagnostics.

## Risks

Mapping ranges must remain contiguous and correctly ordered; off-by-one errors can produce wrong diagnostics or invalid `CHECK`s. Macro provenance is subtle because a cooked range may begin or end in expansion text while diagnostics should sometimes refer back to the replaced source. Compiler insertions intentionally lack a user source position, so callers must tolerate null source locations.

## Test and Build Signals

Signals include correct diagnostics through nested includes and macros, stable source line echoing, successful provenance inversion after cooked source marshaling, correct handling of compiler-inserted spaces/newlines, and no assertion failures when querying empty or boundary ranges.
