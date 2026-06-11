# Research: sources/llvm-project/clang/test/CodeGenCXX/mangle-ms-arg-qualifiers.cpp

Source group: `group-005788-d39de060ea06`
Grouped report: `Docs/researches/groups/group-005788-d39de060ea06_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/mangle-ms-arg-qualifiers.cpp`
Purpose: exhaustive MS ABI parameter mangling table for cv/restrict qualifiers, pointer qualifiers, references, arrays, rvalue references, function pointers, backreferences, typedefs, and VLA-like parameters. Important symbols are the many `foo_*`, `mangle_*`, `ret_fnptrarray`, `pr23325`, and `vla_arg` cases; both 32-bit and 64-bit MS ABIs are checked. Integration role: broad regression net for `MicrosoftMangle` type serialization and backref reuse. Risk: tiny qualifier-handling changes can fan out into many distinct mangling regressions.
