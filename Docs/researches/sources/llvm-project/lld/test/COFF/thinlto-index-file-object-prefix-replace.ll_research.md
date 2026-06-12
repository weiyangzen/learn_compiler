# Research: sources/llvm-project/lld/test/COFF/thinlto-index-file-object-prefix-replace.ll

## Purpose
Validates the optional linked-objects output file for `-thinlto-index-only` and its interaction with prefix replacement.

## Important APIs/Data Structures
`opt -module-summary`, `lld-link -thinlto-index-only:<file>`, `-thinlto-prefix-replace`, `.thinlto.bc` files, and FileCheck.

## Control Flow
The test links modules under an `old` prefix, first without replacement, then with backend-output prefix replacement, then with both backend and linked-object prefix replacement. It checks generated index files and linked-object list contents.

## Dependencies
Depends on ThinLTO index-only output naming, path rewriting, and linked-object manifest emission.

## Integration Points
Covers distributed build integration where backend artifacts and object manifests must be remapped into a different directory tree.

## Risks
Incorrect prefix replacement can write indexes to one path while reporting object paths from another, breaking remote execution handoff.

## Test/Build Signals
FileCheck expects `old/...`, then `new/...`, then `obj/...` entries in the linked-objects files, with matching `.thinlto.bc` outputs.
