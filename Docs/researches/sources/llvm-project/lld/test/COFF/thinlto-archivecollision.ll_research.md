# Research: sources/llvm-project/lld/test/COFF/thinlto-archivecollision.ll

## Purpose
Ensures ThinLTO saved resolution files assign collision-free synthetic names to archive members with the same basename inside one library.

## Important APIs/Data Structures
`opt -thinlto-bc`, `llvm-ar`, `lld-link -lldsavetemps`, ThinLTO resolution files, and archive member naming.

## Control Flow
Two different `bar.obj` files from separate directories are archived into one library and linked with a main bitcode file. The saved resolution file is checked for distinct `libbar.libbar.objN` entries.

## Dependencies
Depends on ThinLTO summary loading from archives, archive member disambiguation, and resolution file emission.

## Integration Points
Covers distributed ThinLTO bookkeeping when archive members would otherwise collide by filename.

## Risks
Name collisions can overwrite temporary files or merge resolution records for different modules.

## Test/Build Signals
The resolution file must list `main.obj` and two numbered `libbar.libbar.obj` records for `foo` and `bar`.
