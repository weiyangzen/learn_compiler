# Research: sources/llvm-project/lld/test/COFF/Inputs/import.yaml

## Purpose
Minimal AMD64 COFF object that references two external exported functions from `.text`. It is used to drive import resolution and export/import map behavior.

## Important APIs/Data Structures
Defines `.text` section data with two `IMAGE_REL_AMD64_ADDR32NB` relocations to `exportfn1` and `exportfn2`, a `main` external symbol, and unresolved externals `exportfn1` and `exportfn2`.

## Control Flow
yaml2obj creates an object whose code/data contains two image-base-relative references. During linking, lld resolves those external symbols from import libraries, exports, or companion objects and applies the relocations.

## Dependencies
Depends on AMD64 COFF relocation handling, external symbol resolution, and whichever test fixture provides `exportfn1`/`exportfn2`.

## Integration Points
Feeds import, map, and export tests that need a simple consumer object referencing two external functions.

## Risks
The relocation type is specific to image-relative addressing; changing it can alter output values and expected diagnostics. Symbol names must match provider fixtures exactly.

## Test/Build Signals
Tests should show `main` linked and both external references resolved, with no undefined-symbol diagnostics and expected import/map entries.

