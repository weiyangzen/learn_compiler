# Research: sources/llvm-project/lld/test/COFF/thinlto-whole-archives.ll

## Purpose
Checks ThinLTO resolution-file naming when all bitcode archive members are loaded through `-wholearchive`.

## Important APIs/Data Structures
`opt -thinlto-bc`, `llvm-ar`, `lld-link -wholearchive -lldsavetemps`, and ThinLTO resolution files.

## Control Flow
A main module and an archive containing two bitcode members are linked with whole-archive. The saved resolution file is checked to ensure both members are represented with disambiguated archive-qualified names.

## Dependencies
Depends on whole-archive loading, ThinLTO summary processing for archive members, and temporary name generation.

## Integration Points
Covers the all-members archive mode used by some build systems while preserving ThinLTO per-module records.

## Risks
Whole-archive could bypass lazy naming paths and collide or omit member resolution records.

## Test/Build Signals
FileCheck expects `main.obj` plus two `a.libbar.objN` records for `foo` and `bar`.
