# Research: sources/llvm-project/clang/test/CodeGen/keep-persistent-storage-variables.cpp

Source group: `group-005768-7765d6e6a3cd`
Grouped report: `Docs/researches/groups/group-005768-7765d6e6a3cd_research.md`

## `sources/llvm-project/clang/test/CodeGen/keep-persistent-storage-variables.cpp`
Purpose: checks `-fkeep-persistent-storage-variables` preserves otherwise-discardable globals/statics/thread-locals by adding them to `llvm.used`/`llvm.compiler.used`. Important symbols include `g1`-`g6`, TLS vars `tl1`-`tl5`, local statics in `test3`/`test5`, `ST::s6`, anonymous union `v7`, and structured binding backing storage `v8`. Dependencies are C++ IR emission on ELF and AIX/XCOFF. Integration role: keeps persistent storage visible for tooling or interactive environments. Risk: coverage includes uncommon entities like structured-binding storage and anonymous namespaces.
