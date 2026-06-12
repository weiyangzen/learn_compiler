# Research: sources/llvm-project/lld/test/COFF/pdb-thinlto.ll

## Purpose
Ensures ThinLTO object caching does not change the module names recorded in the generated PDB.

## Important APIs/Data Structures
`opt -thinlto-bc`, `lld-link /lldltocache`, `/debug`, `/pdb`, and `llvm-pdbutil dump --modules`.

## Control Flow
The test creates two ThinLTO bitcode inputs, links once with an empty cache, dumps module records, then links again with the populated cache and repeats the same check.

## Dependencies
Depends on ThinLTO backend object naming, LLD's native object cache, and PDB DBI module records.

## Integration Points
Covers the ThinLTO backend-to-PDB integration where temporary native object paths become debugger module descriptors.

## Risks
Cache hits could reuse opaque cache filenames in the PDB, causing non-deterministic or unhelpful debug module names.

## Test/Build Signals
Both links must produce modules named like `main.exe.lto.main.obj`, `main.exe.lto.foo.obj`, and `* Linker *`.
