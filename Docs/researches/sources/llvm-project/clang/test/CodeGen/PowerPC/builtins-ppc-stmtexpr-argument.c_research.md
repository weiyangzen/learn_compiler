# Research: sources/llvm-project/clang/test/CodeGen/PowerPC/builtins-ppc-stmtexpr-argument.c

Source group: `group-005172-3829a2166721`
Grouped report: `Docs/researches/groups/group-005172-3829a2166721_research.md`

## `sources/llvm-project/clang/test/CodeGen/PowerPC/builtins-ppc-stmtexpr-argument.c`
- Purpose: ensures a statement-expression argument passed to a PPC builtin-like macro (`__fric`) is evaluated once.
- Configuration: runs on pwr7 and pwr8 64-bit Linux targets.
- Important symbols: single function `test_fric()`.
- Dependencies: the `__fric` builtin/macro lowers to `llvm.rint.f64`; the statement expression `({double d; d;})` is the key input.
- Integration role: frontend semantic/codegen regression test preventing duplicate evaluation of macro/builtin arguments with side-effect-capable GNU statement expressions.
- Risks: it checks a specific temporary-allocation pattern, so frontend cleanup around expression materialization could require updates.
- Study notes: despite being in a PowerPC test directory, the interesting property is generic argument evaluation discipline, not PowerPC-specific instruction selection.
