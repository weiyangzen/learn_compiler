# Research: sources/llvm-project/lld/test/COFF/thinlto-archives.ll

## Purpose
Checks ThinLTO saved resolution naming for bitcode members loaded from separate archives. The important case is two archive members with the same object basename but different archive owners.

## Important APIs/Data Structures
`opt -thinlto-bc`, `llvm-ar`, `lld-link -lldsavetemps`, archive libraries, ThinLTO resolution files, and per-symbol resolution flags.

## Control Flow
The test builds a main bitcode object, two directories each containing a `bar.obj`, and two archives `a.lib` and `b.lib`. Linking with saved temps should load both archive members and write a resolution file whose synthetic names include the archive name and a numeric disambiguator.

## Dependencies
Depends on archive loading, lazy symbol resolution for `foo` and `bar`, ThinLTO module identifiers, and saved temporary naming. It also relies on the companion input files `lto-dep.ll` and `bar.ll` to provide distinct symbols.

## Integration Points
Covers stable resolution output for builds that use multiple libraries with overlapping member basenames. Those resolution records are consumed when diagnosing or replaying ThinLTO backend decisions.

## Risks
Without archive-qualified names, ThinLTO artifacts can collide and lose per-module resolution data. A collision here would be subtle because the link might still succeed while saved diagnostics or backend handoff files refer to the wrong module.

## Test/Build Signals
FileCheck expects `main.obj`, then `a.libbar.objN` for `foo`, and `b.libbar.objN` for `bar` in `main.exe.resolution.txt`.
