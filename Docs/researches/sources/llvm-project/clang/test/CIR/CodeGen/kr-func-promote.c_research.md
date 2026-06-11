# Research: sources/llvm-project/clang/test/CIR/CodeGen/kr-func-promote.c

Source group: `group-005058-50371b8b166f`
Grouped report: `Docs/researches/groups/group-005058-50371b8b166f_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/kr-func-promote.c`
- Purpose: validates K&R function definition argument promotion and storage in CIR/LLVM, while also checking deprecation diagnostics.
- Important symbols: `foo(x) short x;` and `bar(f) float f;`.
- Dependencies/integration: CIR function signatures take promoted `int`/`double` args, then immediately cast/store to declared local types `short`/`float`; LLVM/OGCG parity matches.
- Risks/study notes: old-C compatibility corner case only. The embedded `expected-warning` lines show this is intentionally testing deprecated-but-supported syntax.
