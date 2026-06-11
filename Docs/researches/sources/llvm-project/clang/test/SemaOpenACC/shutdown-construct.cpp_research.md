# Research: sources/llvm-project/clang/test/SemaOpenACC/shutdown-construct.cpp

Source group: `group-006091-703b86465d1d`
Grouped report: `Docs/researches/groups/group-006091-703b86465d1d_research.md`

## `sources/llvm-project/clang/test/SemaOpenACC/shutdown-construct.cpp`
Purpose: semantic checks for `shutdown` clause typing, duplicates, and template instantiation. Important symbols: same conversion helper structs plus `HasStuff` and `TestInst<T>`. Dependencies: `-fopenacc -verify`. Integration role: confirms `if` requires contextual bool, `device_num` requires integer type, `device_type` takes one architecture, and duplicate `if/device_num` are rejected. Risks: instantiated diagnostics depend on template notes and conversion ranking. Study notes: this is the `shutdown` analogue of `set`, but without required data-motion clauses.
