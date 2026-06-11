# Research: sources/llvm-project/clang/test/Sema/builtin-amdgcn-fence-failure.cpp

Source group: `group-006050-66f91380c3d0`
Grouped report: `Docs/researches/groups/group-006050-66f91380c3d0_research.md`

## `sources/llvm-project/clang/test/Sema/builtin-amdgcn-fence-failure.cpp`
Purpose: checks invalid synchronization-scope string handling for `__builtin_amdgcn_fence`. Single function passes `"foobar"` and `FileCheck`s the emitted error text. Integration role: small parser/diagnostic guard for AMDGCN builtin scope validation.
