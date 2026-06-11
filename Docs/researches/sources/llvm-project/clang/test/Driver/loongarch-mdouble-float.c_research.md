# Research: sources/llvm-project/clang/test/Driver/loongarch-mdouble-float.c

Source group: `group-005812-93a5a337b132`
Grouped report: `Docs/researches/groups/group-005812-93a5a337b132_research.md`

## `sources/llvm-project/clang/test/Driver/loongarch-mdouble-float.c`
Purpose: verifies LoongArch `-mdouble-float` canonicalizes to FPU64 plus `lp64d`, warns on conflicting `-mfpu`/`-mabi`, and preserves the choice in emitted LLVM IR attributes. Important checks are `CC1` for `+f`, `+d`, `-target-abi lp64d`, `WARN*` for conflict diagnostics, and `IR` for `"target-features"`. Integration role: guards driver-to-cc1 lowering and IR metadata consistency for the double-float preset. Risk: exact warning wording and option precedence are intentionally locked down here.
