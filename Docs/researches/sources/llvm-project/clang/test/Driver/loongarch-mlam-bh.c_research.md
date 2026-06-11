# Research: sources/llvm-project/clang/test/Driver/loongarch-mlam-bh.c

Source group: `group-005812-93a5a337b132`
Grouped report: `Docs/researches/groups/group-005812-93a5a337b132_research.md`

## `sources/llvm-project/clang/test/Driver/loongarch-mlam-bh.c`
Purpose: validates `-mlam-bh` / `-mno-lam-bh` as a pure target-feature toggle. Checks mirror both cc1 arguments and IR `"target-features"` emission, with order-sensitive override coverage. Integration role: keeps the driver/backend contract stable for this architecture extension. Study note: this file follows the common “cc1 + IR + last flag wins” pattern reused across many LoongArch feature tests.
