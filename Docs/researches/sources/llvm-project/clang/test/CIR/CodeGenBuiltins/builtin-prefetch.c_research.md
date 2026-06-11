# Research: sources/llvm-project/clang/test/CIR/CodeGenBuiltins/builtin-prefetch.c

Source group: `group-005068-178579f3fa81`
Grouped report: `Docs/researches/groups/group-005068-178579f3fa81_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGenBuiltins/builtin-prefetch.c`
- Purpose: tests `__builtin_prefetch` lowering variants for default/read/write/locality arguments.
- Important symbols: CIR emits `cir.prefetch read|write locality(n)`, LLVM uses `llvm.prefetch.p0(ptr, rw, locality, cachetype)` with cache type fixed to `1`.
- Dependencies/integration/risk/study notes: small but important mapping test because defaults are semantic (`rw=0`, `locality=3`); the main regression risk is misordered constant arguments or lost defaults.
