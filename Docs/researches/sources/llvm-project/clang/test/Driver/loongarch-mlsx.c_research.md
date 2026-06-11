# Research: sources/llvm-project/clang/test/Driver/loongarch-mlsx.c

Source group: `group-005812-93a5a337b132`
Grouped report: `Docs/researches/groups/group-005812-93a5a337b132_research.md`

## `sources/llvm-project/clang/test/Driver/loongarch-mlsx.c`
Purpose: validates `-mlsx` / `-mno-lsx` target-feature lowering and interaction with `-mno-lasx`. Checks show `+lsx` when enabled and `-lsx` when disabled, both in cc1 and IR. Integration role: establishes baseline SIMD enablement independent of LASX. Risk: this file intentionally tests option precedence, not emitted instructions.
