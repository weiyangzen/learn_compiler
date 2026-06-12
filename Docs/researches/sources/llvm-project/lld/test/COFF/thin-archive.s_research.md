# Research: sources/llvm-project/lld/test/COFF/thin-archive.s

## Purpose
Tests archive symbol indexes, thin archive loading, whole-archive behavior, and diagnostics when a thin archive member object is missing.

## Important APIs/Data Structures
`llvm-mc`, `lld-link /lib`, `/llvmlibindex`, `/llvmlibthin`, `/wholearchive`, response files, `llvm-nm --print-armap`, demangling controls, and archive member loading.

## Control Flow
The test builds normal and thin libraries with and without symbol indexes, checks archive maps, links through symbol-triggered and whole-archive loading, deletes the member object, then verifies missing-member diagnostics in demangled and raw-name modes.

## Dependencies
Depends on COFF archive writer options, thin archive path references, lazy symbol resolution, and LLD_IN_TEST diagnostic determinism.

## Integration Points
Covers LLD's library producer and consumer behavior for thin archives, including error messages used by build systems.

## Risks
Bad indexes prevent lazy loading; bad path diagnostics make missing thin members difficult to repair; whole-archive and symbol-triggered loading must report different contexts.

## Test/Build Signals
FileCheck validates armap presence/absence, verbose load messages, and missing-object diagnostics.
