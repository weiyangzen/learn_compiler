# Research: sources/llvm-project/lld/test/COFF/Inputs/locally-imported-def.s

## Purpose
Defines a local function `f` for tests involving symbols that may otherwise be treated as imported. It provides the real definition side of a local-import scenario.

## Important APIs/Data Structures
Uses `.text`, global `f`, label `f`, and `ret`.

## Control Flow
When linked with an object that calls `__imp_f`, this definition lets the linker test local resolution, import thunk behavior, or diagnostics for inconsistent import/local symbol use.

## Dependencies
Depends on COFF symbol resolution and x86/x64 assembly syntax accepted by the parent test target.

## Integration Points
Paired with `locally-imported-imp.s`, which references `__imp_f`.

## Risks
The test relies on exact names `f` and `__imp_f`; decoration changes alter whether lld treats the pair as related.

## Test/Build Signals
Expected signals are either successful local import resolution or the specific diagnostic/output asserted by the parent test.

