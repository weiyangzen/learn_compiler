# Research: sources/llvm-project/lld/test/COFF/Inputs/beta.ll

## Purpose
Provides a consumer IR module that imports `f` and defines `g` calling it.

## Important APIs/Data Structures
Declares `dllimport void @f()` and defines `g` with a tail call to `f`.

## Control Flow
Compilation emits an imported reference to `f`; linking against an exporter exercises import thunk/IAT behavior.

## Dependencies
Depends on LLVM IR `dllimport` semantics and COFF lowering.

## Integration Points
Often pairs with `alpha.ll` as provider and consumer for DLL import/export tests.

## Risks
Removing `dllimport` would change relocation/import behavior. Tail-call lowering may vary by target, so tests should control target settings.

## Test/Build Signals
Signals include successful IR compilation and linker checks for imports or calls to `f`.
