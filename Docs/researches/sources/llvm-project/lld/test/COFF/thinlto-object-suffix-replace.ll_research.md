# Research: sources/llvm-project/lld/test/COFF/thinlto-object-suffix-replace.ll

## Purpose
Tests `-thinlto-object-suffix-replace` for minimized thin-link bitcode inputs and validates malformed option diagnostics.

## Important APIs/Data Structures
`opt -thinlto-bc -thin-link-bitcode-file`, `lld-link -thinlto-index-only`, `-thinlto-object-suffix-replace`, `diff`, and FileCheck.

## Control Flow
The test first generates an index from the full bitcode object, then deletes that object and links the minimized thin-link bitcode while mapping its suffix back to `.obj`. The resulting index must match. It also checks bad `old;new` syntax and a no-match fallback filename.

## Dependencies
Depends on ThinLTO minimized bitcode support, object path remapping, and option parsing.

## Integration Points
Covers distributed builds that use minimized thin-link files while needing backend indexes named for original object files.

## Risks
Wrong suffix mapping can emit indexes at unusable paths or fail when full bitcode objects are intentionally absent.

## Test/Build Signals
A `diff` of original and remapped indexes must succeed, malformed syntax must error, and no-match mode must create `<input>.thinlto.bc`.
