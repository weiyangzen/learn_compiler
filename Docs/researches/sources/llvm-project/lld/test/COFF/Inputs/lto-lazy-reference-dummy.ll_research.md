# Research: sources/llvm-project/lld/test/COFF/Inputs/lto-lazy-reference-dummy.ll

## Purpose
Provides a small i686 LTO module defining `dummy`. It is used as a lazy archive member target for tests involving constants and delayed extraction.

## Important APIs/Data Structures
Uses i686 Windows MSVC target and `define void @dummy()`.

## Control Flow
Archive or lazy resolution can extract this module only when a reference to `dummy` becomes live, letting tests observe whether LTO-created references trigger archive extraction at the correct time.

## Dependencies
Depends on bitcode archive handling, i686 LTO, and lld lazy symbol resolution.

## Integration Points
Paired with `lto-lazy-reference-quadruple.ll`, which declares and calls `dummy`.

## Risks
If `dummy` is optimized away or renamed, lazy extraction coverage is lost.

## Test/Build Signals
Expected signal is extraction/resolution of `dummy` only when the paired module's reference is live.

