# Research: sources/llvm-project/clang/test/CodeGenCXX/PR5863-unreachable-block.cpp

Source group: `group-005777-dde1bc09357f`
Grouped report: `Docs/researches/groups/group-005777-dde1bc09357f_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/PR5863-unreachable-block.cpp`
Exception CFG crash reproducer requiring nested try/catch, a conditional throw, and an inner empty try/catch. Integration role is forming sane EH blocks even with effectively unreachable paths.
