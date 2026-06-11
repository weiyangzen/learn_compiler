# Research: sources/llvm-project/clang/test/Sema/zvk-invalid-features.c

Source group: `group-006061-fedbe540761f`
Grouped report: `Docs/researches/groups/group-006061-fedbe540761f_research.md`

## `sources/llvm-project/clang/test/Sema/zvk-invalid-features.c`
RISC-V vector crypto negative test: with only `+v`, calls from `<riscv_vector.h>` to `zvbb`, `zvbc`, `zvkb`, `zvkg`, `zvkned`, `zvknha`, `zvknhb`, `zvksed`, and `zvksh` builtins must error. The file is effectively a feature-gating contract for header-generated builtin wrappers.
