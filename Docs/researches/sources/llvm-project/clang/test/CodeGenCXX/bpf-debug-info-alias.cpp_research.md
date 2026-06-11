# Research: sources/llvm-project/clang/test/CodeGenCXX/bpf-debug-info-alias.cpp

Source group: `group-005781-cd8444ecdb84`
Grouped report: `Docs/researches/groups/group-005781-cd8444ecdb84_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/bpf-debug-info-alias.cpp`
Debug-info test for aliases on the BPF target. It defines function alias `__cat_op0` to `e` and variable alias `alias_var` to `global_var`, then checks both LLVM aliases and matching `DIImportedEntity` metadata referring back to the aliased subprogram/global. Integration role is DWARF/debug metadata correctness for alias declarations; risk is divergence between IR aliasing and debug entity ownership.
