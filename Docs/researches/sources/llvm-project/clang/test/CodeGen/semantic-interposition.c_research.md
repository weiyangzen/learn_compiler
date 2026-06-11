# Research: sources/llvm-project/clang/test/CodeGen/semantic-interposition.c

Source group: `group-005775-682b8a5fba0b`
Grouped report: `Docs/researches/groups/group-005775-682b8a5fba0b_research.md`

## `sources/llvm-project/clang/test/CodeGen/semantic-interposition.c`
Purpose: checks how `-fsemantic-interposition`, its default opposite, and `-fhalf-no-semantic-interposition` affect IR linkage and module metadata. `func` should be `dso_local` only in the non-preemptible mode, while metadata `!"SemanticInterposition"` appears only under full semantic interposition; `foo` keeps globals, `ifunc`, and external calls live. Risk area is preemption-sensitive optimization behavior: wrong `dso_local` or missing metadata changes aliasing and interprocedural optimization legality.
