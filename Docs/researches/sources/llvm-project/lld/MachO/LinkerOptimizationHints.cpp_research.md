# Research: sources/llvm-project/lld/MachO/LinkerOptimizationHints.cpp

## Purpose
`LinkerOptimizationHints.cpp` implements application of ARM64 Mach-O linker optimization hints from `LC_LINKER_OPTIMIZATION_HINT`. These hints identify multi-instruction address materialization sequences that can be relaxed after final addresses are assigned. The code rewrites eligible sequences to shorter forms and replaces removed instructions with NOPs without changing section sizes.

## Important APIs/Data Structures
The public entry point is `macho::applyOptimizationHints(uint8_t *outBuf, const ObjFile &obj)`. Internal instruction models include `Adrp`, `Add`, `Ldr`, and `ExtendType`. Helpers parse and write ARM64 instructions: `parseAdrp`, `parseAdd`, `parseLdr`, `writeAdr`, `writeNop`, `writeLiteralLdr`, and `writeImmediateLdr`. Transform helpers include `applyAdrpAdd`, `applyAdrpAdrp`, `applyAdrpLdr`, `applyAdrpLdrGot`, `applyAdrpAddLdr`, and `applyAdrpLdrGotLdr`. `forEachHint` decodes ULEB128 hint streams.

## Control Flow
`applyOptimizationHints` obtains hint data from the `ObjFile`, then maintains a cached current `ConcatInputSection` for hint addresses. `findSection` maps input object addresses to live, emitted subsections and locates the corresponding output buffer. `isValidOffset` rejects hints spanning sections. The first pass applies all supported non-`ADRP_ADRP` transformations. If any `ADRP_ADRP` hints are present, a second pass applies them after other transformations to avoid invalidating register values used by `ADRP_ADD` relaxations.

## Dependencies
This file depends on ARM64 instruction encodings, Mach-O LOH constants, endian read/write helpers, ULEB128 decoding, `pageBits` from ARM64 common support, lld error reporting, and `ObjFile`/`Section`/`Subsection`/`ConcatInputSection` structures. It assumes final virtual addresses and output offsets have already been assigned.

## Integration Points
The writer invokes this after emitting and relocating object contents into the output buffer. It interacts with GOT load relaxation performed during relocation writing: GOT sequences may have been changed from `adrp+ldr` to `adrp+add`, and LOH handling accounts for both forms. The output buffer is patched in-place, affecting final code bytes but not layout.

## Risks
Instruction matching is intentionally conservative but architecture-specific. Incorrect offset-to-section mapping could patch the wrong bytes. Hints with too many arguments are skipped; unsupported `ADRP_ADD_STR` and `ADRP_LDR_GOT_STR` are TODOs. The code reports cross-section hints as errors but silently ignores many ineligible instruction forms. Register and range checks are critical because rewrites preserve binary size but alter dataflow.

## Test/Build Signals
Tests should cover each supported LOH kind, boundary ranges for ADR/LDR literals, GOT-relaxed and non-relaxed forms, cross-section diagnostics, dead-stripped sections, and second-pass `ADRP_ADRP` ordering. No build or tests were run for this research report.
