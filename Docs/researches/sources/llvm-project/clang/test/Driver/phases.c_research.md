# Research: sources/llvm-project/clang/test/Driver/phases.c

Source group: `group-005815-daf40665f553`
Grouped report: `Docs/researches/groups/group-005815-daf40665f553_research.md`

## `sources/llvm-project/clang/test/Driver/phases.c`
Canonical phase-graph test covering basic language kinds, Darwin universal binaries, `bind-arch`/`lipo`, analyzer mode, PCH mode, arch defaulting, and Darwin’s special `.s` handling. It depends on `-ccc-print-phases` and exact action numbering, so its integration role is to define the driver’s action DAG semantics across common compile modes. Risk is high brittleness to phase-graph refactors, but it is one of the best study files for the driver’s abstract pipeline model.
