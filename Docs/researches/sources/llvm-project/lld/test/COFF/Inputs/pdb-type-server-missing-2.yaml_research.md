# Research: sources/llvm-project/lld/test/COFF/Inputs/pdb-type-server-missing-2.yaml

## Purpose
This compact AMD64 COFF YAML fixture contains only enough object structure to reference a definitely missing type-server PDB. It is a focused negative input for missing type server diagnostics.

## Important APIs/Data Structures
The important structure is `.debug$T` with one `LF_TYPESERVER2` record. That record uses GUID `{1B19DF01-BF22-426B-96CE-5258B8329FE5}`, age `18`, and path `C:\src\llvm-project\build\definitely_not_found_for_sure.pdb`. The only other section is `.text$mn`, and the symbol table describes `.debug$T`.

## Control Flow
There is no meaningful executable or symbol debug flow. The consumer reaches the type stream, sees the type-server reference, attempts to resolve the PDB path, and should report that it is missing.

## Dependencies
The fixture depends on COFF YAML parsing, CodeView `LF_TYPESERVER2` parsing, and path lookup behavior for external PDBs. It intentionally avoids other debug records so the missing-PDB behavior is isolated.

## Integration Points
It integrates directly with tests that validate error reporting for absent type servers. Because it is minimal, it is useful for checking the type-server lookup path without unrelated line, symbol, or relocation noise.

## Risks
The fixture's value comes from its minimalism. Adding normal symbol records can make failures less clearly attributable to missing type server resolution. The path string should remain obviously unique and unavailable.

## Test/Build Signals
Signals include successful conversion to an object, recognition of the `LF_TYPESERVER2` record, zero relocations in `.debug$T`, and a missing-file diagnostic for `definitely_not_found_for_sure.pdb`.
