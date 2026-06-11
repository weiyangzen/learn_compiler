# Research: sources/llvm-project/clang/test/CodeGen/attr-target-general-regs-only-x86.c

Source group: `group-005753-c2a9a2cb9504`
Grouped report: `Docs/researches/groups/group-005753-c2a9a2cb9504_research.md`

## `sources/llvm-project/clang/test/CodeGen/attr-target-general-regs-only-x86.c`
Purpose: isolates `general-regs-only` parsing and ordering on x86. `f`, `f_before`, and `f_after` show that putting `general-regs-only` before or after `avx2` changes the final enabled feature set. Integration role is target-option parser regression coverage; study note is that later feature toggles can re-enable vector state after `general-regs-only`.
