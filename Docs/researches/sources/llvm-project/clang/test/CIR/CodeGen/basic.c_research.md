# Research: sources/llvm-project/clang/test/CIR/CodeGen/basic.c

Source group: `group-005053-504110f29ec5`
Grouped report: `Docs/researches/groups/group-005053-504110f29ec5_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/basic.c`
Purpose: broad smoke test for fundamental C CIR generation: enums, globals, locals, returns, loops, loads/stores, varargs, arithmetic, and constant folding.

- Configuration: `x86_64-unknown-linux-gnu`, `-Wno-unused-value`; CIR/LLVM/OGCG compared.
- Important symbols: enum globals `a/b/c`; functions `f1`..`f10`, `max_size`, `test_char_literal`, and global `gv`.
- Dependencies/integration: validates common CIR ops such as `cir.alloca`, `cir.load/store`, `cir.return`, `cir.for`, `cir.get_global`, arithmetic ops, constants, and argument attributes like `llvm.noundef`.
- Key behaviors: CIR keeps explicit retval slots where OGCG often returns directly; null statements and infinite empty loops still get structured CIR; global loads use `cir.get_global`; `max_size` shows constant-folded arithmetic in LLVM/OGCG but still explicit CIR arithmetic.
- Risks: some checks are style-sensitive rather than semantic, especially around alloca/retval patterns; the `CHECK` prefix is shared across enum/global checks and later fragments.
- Study notes: this file is the baseline reference for CIR textual idioms before more specialized tests.
