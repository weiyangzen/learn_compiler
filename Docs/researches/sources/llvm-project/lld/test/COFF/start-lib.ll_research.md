# Research: sources/llvm-project/lld/test/COFF/start-lib.ll

## Purpose
Comprehensively tests `/start-lib` lazy object semantics for native COFF objects and ThinLTO bitcode inputs.

## Important APIs/Data Structures
`split-file`, `llc`, `opt -thinlto-bc`, `lld-link -start-lib -end-lib`, `/lldmap`, `/opt:noref`, and map-file FileCheck patterns.

## Control Flow
The file defines multiple embedded IR modules. It first compares eager object linking with start-lib grouping, then verifies lazy objects can be loaded from before or after their referrers and that cyclic references across start-lib members do not create duplicate-symbol errors.

## Dependencies
Depends on lazy archive-like object handling, ThinLTO bitcode symbol summaries, map output, and COFF symbol resolution.

## Integration Points
Covers `/start-lib` as a command-line archive substitute across both regular object and LTO pipelines.

## Risks
Incorrect lazy resolution can either pull too many members, miss required members, or mishandle cycles and produce duplicate definitions.

## Test/Build Signals
Map checks distinguish loaded `foo`/`bar` symbols in eager vs lazy modes, and later links must succeed for ordering and cycle scenarios.
