# Research: sources/llvm-project/clang/test/CodeGenCXX/instantiate-blocks.cpp

Source group: `group-005787-17c2a56c9baa`
Grouped report: `Docs/researches/groups/group-005787-17c2a56c9baa_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/instantiate-blocks.cpp`
- Purpose: smoke tests block literal instantiation inside function templates, including captured template parameters and `__block` storage.
- Important symbols/config: template `foo(T)` with block declarations, overloaded `foo(T,T1)` with captured `block_arg` / `byref_block_arg`, namespace `rdar6182276`.
- Dependencies/integration: `-fblocks`, compile-only IR emission.
- Risks/study notes: primarily crash/regression coverage for template instantiation of block types and captures.
