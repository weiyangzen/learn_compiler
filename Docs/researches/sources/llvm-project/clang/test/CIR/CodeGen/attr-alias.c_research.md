# Research: sources/llvm-project/clang/test/CIR/CodeGen/attr-alias.c

Source group: `group-005053-504110f29ec5`
Grouped report: `Docs/researches/groups/group-005053-504110f29ec5_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/attr-alias.c`
Purpose: checks emission of ELF-style `alias` attributes for variables and functions, including prior extern declarations and weak aliases.

- Configuration: CIR, CIR-to-LLVM, and normal LLVM on `x86_64-unknown-linux-gnu`.
- Important symbols: `alias_var/alias_func`, `prior_decl_var/prior_decl_func`, `weak_var_alias/weak_func_alias`, and `test13_alias`.
- Dependencies/integration: exercises CIR symbol-table replacement and alias op emission (`cir.global ... alias(...)`, `cir.func ... alias(...)`), then verifies LLVM aliases match.
- Key behaviors: a prior plain `extern` must be replaced by the alias declaration rather than leaving duplicate symbols; `weak` changes alias linkage; function and variable aliases both work; aliasing with a mismatched visible type (`test13_alias`) must not assert.
- Risks: sensitive to declaration-merging behavior and linkage selection; weak alias coverage likely guards a specific branch in CIR symbol emission.
- Study notes: `test13` is the interesting negative/regression case, not a functional alias ABI test.
