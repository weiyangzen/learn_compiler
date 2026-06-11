# Research: sources/llvm-project/clang/test/CodeGen/attr-x86-interrupt.c

Source group: `group-005753-c2a9a2cb9504`
Grouped report: `Docs/researches/groups/group-005753-c2a9a2cb9504_research.md`

## `sources/llvm-project/clang/test/CodeGen/attr-x86-interrupt.c`
Purpose: verifies x86/x86_64 interrupt functions use `x86_intrcc`, are retained in `llvm.used`/`llvm.compiler.used`, and always carry `"disable-tail-calls"="true"` across Linux and Windows ABIs. Key symbols are `foo7` and `foo8`, with `uword` changing width by target. Integration role is interrupt ABI lowering; risk is target-specific used-list selection and parameter passing rules.
