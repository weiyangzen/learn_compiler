# Research: sources/llvm-project/clang/test/CodeGen/predefined-expr.c

Source group: `group-005773-2c105d421b7d`
Grouped report: `Docs/researches/groups/group-005773-2c105d421b7d_research.md`

## `sources/llvm-project/clang/test/CodeGen/predefined-expr.c`
Purpose: checks emission of `__func__`, `__FUNCTION__`, and `__PRETTY_FUNCTION__` strings for normal, `extern`, `__private_extern__`, captured-statement, and `static` functions. Important symbols are `plainFunction`, `externFunction`, `privateExternFunction`, `functionWithCapturedStmt`, `staticFunction`, and `main`; dependency is Itanium ABI string spelling plus `printf`. Integration role: validates front-end predefined-expression materialization and naming context handling; risk is exact string brittleness.
