# Research: sources/llvm-project/lld/ELF/RelocScan.h

## Purpose

This header defines the per-input-section relocation scanner helper used by ELF lld. It provides fast classification utilities, normalized scanning of REL/RELA/CREL entries, common TLS relocation transformations, hot-path processing for common PC-relative call relocations, and dispatch from a section's relocation storage format to target-specific scan implementations.

## Important APIs/Data Structures

`buildMask` and `oneof` implement a constexpr two-word bitmask membership test for `RelExpr` values. This is used throughout relocation code for compact, fast expression classification.

`RelocScan` owns the current `Ctx` and active `InputSectionBase`. Its important methods are:

- `scan` to read a relocation entry, map raw type to `RelExpr`, resolve the symbol, report undefined symbols, and call `process`.
- `getAddend` to choose explicit addends or target-provided implicit addends.
- `scanEhSection` for `.eh_frame` relocation scanning.
- `maybeReportUndefined`, `checkTlsLe`, `isStaticLinkTimeConstant`, `process`, and `processAux`, implemented in `Relocations.cpp`.
- `processR_PC` and `processR_PLT_PC`, inlined for common relocation forms.
- `handleTlsIe`, `handleTlsLd`, `handleTlsGd`, and `handleTlsDesc` for target-shared TLS model lowering.

`scanSection1` selects CREL, REL, or RELA relocation arrays and invokes target-specific `scanSectionImpl`.

## Control Flow

For each relocation entry, `scan` obtains the symbol index, symbol, offset, target-derived expression, and addend. Undefined non-marker symbols are buffered as diagnostics. Otherwise, `process` decides whether the relocation needs GOT, PLT, TLS, dynamic relocation, or can be kept as a static relocation.

The inlined `processR_PC` and `processR_PLT_PC` short-circuit very common cases: non-preemptible direct references become plain `R_PC`, while preemptible PLT references set `NEEDS_PLT`. TLS helpers rewrite General Dynamic or Local Dynamic models toward Initial Exec or Local Exec where link mode and symbol preemptibility allow it.

## Dependencies

The header depends on configuration, input files, input sections, relocation declarations, synthetic sections, and target hooks. It uses LLVM, ELF, and object namespaces directly. Within the listed subset it sits between `Relocations.h` declarations and `Relocations.cpp` implementations.

## Integration Points

Target backends supply `getRelExpr`, `getImplicitAddend`, `usesOnlyLowPageBits`, and scan dispatch. Synthetic sections are touched when TLS/GOT/dynamic relocations are required. `Ctx` carries link mode, target info, synthetic section pointers, and diagnostic state. The per-section relocation list populated here is later consumed during section writing and thunk creation.

## Risks

The hot-path inlined methods duplicate parts of the general `process` decision tree for speed, so they must remain semantically consistent. TLS model relaxation depends on `shared`, symbol preemptibility, and target-specific relocation semantics; a wrong transformation can produce invalid runtime TLS access. `oneof` assumes fewer than 128 `RelExpr` values and asserts that invariant. Implicit addend reads use section content at relocation offsets, so malformed offsets or wrong relocation type handling can cause bad diagnostics or incorrect relocation records.

## Test/Build Signals

Build coverage depends on all target scan implementations compiling through the template dispatch. Behavioral tests should cover REL, RELA, and CREL scanning; common PC-relative calls; undefined symbol buffering; TLS IE/GD/LD/TLSDESC relaxations in shared and executable links; GOT and PLT flag setting; `.eh_frame` handling through the implementation; and target-specific low-page-bit exceptions.
