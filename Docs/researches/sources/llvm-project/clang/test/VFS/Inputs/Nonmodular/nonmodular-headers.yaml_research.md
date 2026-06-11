# Research: sources/llvm-project/clang/test/VFS/Inputs/Nonmodular/nonmodular-headers.yaml

Source group: `group-006096-c10e9f7e65af`
Grouped report: `Docs/researches/groups/group-006096-c10e9f7e65af_research.md`

## `sources/llvm-project/clang/test/VFS/Inputs/Nonmodular/nonmodular-headers.yaml`
Purpose: overlay description that builds a virtual framework header/module layout for `Nonmodular.framework`. It maps `umbrella.h`, `A.h`, and a generated `module.modulemap`; integration role is enabling module import tests over VFS. Risks/study: `case-sensitive: false` and framework-style directory layout matter here.
