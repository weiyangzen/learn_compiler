# Research: sources/llvm-project/lld/test/COFF/thinlto-index-only.ll

## Purpose
Tests basic `-thinlto-index-only` behavior, backend index contents, no executable emission, and thin-archive module paths.

## Important APIs/Data Structures
`opt -thinlto-bc`, `lld-link -thinlto-index-only`, `llvm-bcanalyzer -dump`, `llvm-dis`, `llvm-ar rcsT`, module summary blocks, and `.thinlto.bc` backend indexes.

## Control Flow
The test creates importing, imported, and empty ThinLTO modules. Index-only linking must produce per-module backend indexes and no executable. It then repeats with a thin archive and verifies module paths point to original files.

## Dependencies
Depends on ThinLTO combined index creation, import analysis, bitcode index serialization, and thin archive path preservation.

## Integration Points
Covers distributed ThinLTO index generation for both direct object inputs and archive members.

## Risks
Emitting a binary in index-only mode or losing original archive member paths would break distributed backend orchestration.

## Test/Build Signals
Bitcode analyzer checks module string tables and summary blocks; `not test -e` confirms no executable; `llvm-dis` checks thin archive paths.
