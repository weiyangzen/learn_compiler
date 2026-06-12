# Research: sources/llvm-project/flang/include/flang/Parser/provenance.h

## Purpose

This header defines source provenance tracking for Flang parser input. It maps cooked characters back to original files, included files, macro expansions, and compiler insertions so diagnostics, tooling, and semantic references can recover source locations.

## Important APIs/data structures

- `Provenance` is an offset wrapper with ordering and arithmetic, using offset zero as an invalid/default state.
- `ProvenanceRange` is an interval over `Provenance`.
- `OffsetToProvenanceMappings` maps local byte offsets in cooked buffers or token sequences to provenance ranges.
- `ProvenanceRangeToOffsetMappings` provides partial inverse mapping from original ranges back to cooked offsets, useful for editor location lookup.
- `AllSources` owns source files, include/macro/compiler-insertion origins, search paths, encoding, and diagnostic source emission.
- `CookedSource` buffers prescanned text, stores provenance mappings, marshals text into contiguous data, and records possible fixed-form continuation positions.
- `AllCookedSources` owns all cooked sources and indexes them by `CharBlock`.

## Control flow

Original source content is opened through `AllSources`, producing top-level provenance ranges. Includes, macro calls, and compiler insertions append new origin ranges to the same global provenance space. The prescanner writes cooked bytes into `CookedSource` while adding matching provenance mappings. Once marshaled, parser `CharBlock`s can be mapped back to `ProvenanceRange`, then to source files, paths, lines, columns, or inclusion/macro context.

## Dependencies

The header depends on parser character buffers and source files, `flang/Common` interval and idiom helpers, LLVM `raw_ostream`, and standard containers. It references `AllSources`, `CookedSource`, and `AllCookedSources` across parser subsystems.

## Integration points

- Diagnostics call `AllSources::EmitMessage` through parser drivers.
- `TokenSequence` and prescanning use `OffsetToProvenanceMappings`.
- `Preprocessor` records macro expansion origins.
- `SourceFile` line directives and saved paths feed into source-position queries.
- Tools and editor integrations can use cooked-to-original and original-to-cooked mapping APIs.

## Risks

- Provenance offsets must remain contiguous and valid; invalid zero provenance is easy to misuse.
- Macro and include origins form a forest, so source lookup must handle replacement and top-level paths correctly.
- Inverted mappings are partial and may not exist for all ranges.
- Fixed-form continuation and compiler insertion handling can affect exact diagnostic locations.
- `CharBlock` identity and ordering depend on stable marshaled storage.

## Test/build signals

Tests should validate source positions for ordinary files, includes, line directives, macro expansions, compiler insertions, fixed-form continuations, and diagnostics with source echo. Build signals include parser and diagnostic code compiling against these mapping APIs.
