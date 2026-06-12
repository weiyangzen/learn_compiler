# Research: sources/llvm-project/lld/test/COFF/thinlto-module-order.ll

## Purpose
Ensures ThinLTO index-only linked-object output preserves input processing order despite internal module reordering.

## Important APIs/Data Structures
`opt -thinlto-bc`, `lld-link -thinlto-index-only:<file>`, and linked-object order manifests.

## Control Flow
The test links two modules in normal order and reversed order, writing the index-only manifest each time. FileCheck verifies the manifest follows the command-line order.

## Dependencies
Depends on ThinLTO module list handling and LLD's manifest writer.

## Integration Points
Covers deterministic build-system interfaces where input order can matter for follow-on tooling.

## Risks
Internal optimizer reordering leaking into manifests can make distributed builds nondeterministic or mismatch expected object ordering.

## Test/Build Signals
The manifest must list tmp1 before tmp2 in normal mode and tmp2 before tmp1 in reversed mode.
