# Research: sources/llvm-project/llvm/include/llvm/CodeGen/ReplaceWithVeclib.h

Source group: `group-006178-db9101afa833`
Grouped report: `Docs/researches/groups/group-006178-db9101afa833_research.md`

## `sources/llvm-project/llvm/include/llvm/CodeGen/ReplaceWithVeclib.h`
Declares both new- and legacy-PM passes that replace vector LLVM intrinsics with vector-library calls. Key symbols are `ReplaceWithVeclib` and `ReplaceWithVeclibLegacy`; dependencies include function PM/pass APIs and `Compiler.h`. Integration role: IR-level lowering guided by `TargetLibraryInfo` to libmvec/SVML-style entrypoints. Risks/study notes: ABI-visible `run` and legacy `runOnFunction` mean external users may link against this directly, and legality depends on library mappings not shown here.
