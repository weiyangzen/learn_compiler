# Research: sources/llvm-project/clang/test/CodeGen/complex-convert.c

Source group: `group-005764-f0965a3ba2b9`
Grouped report: `Docs/researches/groups/group-005764-f0965a3ba2b9_research.md`

## `sources/llvm-project/clang/test/CodeGen/complex-convert.c`
- Purpose: exhaustive CodeGen coverage for conversions between scalar integer types and complex integer types, including assignment and binary `+` promotion paths across `signed char`/`unsigned char` and `signed/unsigned long long`.
- Important symbols/configuration: single driver function `foo(...)`; `FileCheck` captures target-dependent bit widths/alignment via `CHSIZE`, `LLSIZE`, `CHALIGN`, `LLALIGN`, and arithmetic promotion width `ARSIZE`; final regression `pr44624` checks a former crash on casting global `_Complex int a` to `_Complex double`.
- Dependencies/integration/risk/study notes: depends on `%clang_cc1 -emit-llvm` and stable LLVM IR shape for complex layout `{T,T}`, `getelementptr`, `sext`/`zext`/`trunc`, and real-part-only scalar extraction; risk is brittleness because the test encodes many exact instruction sequences, but that is intentional for ABI/codegen locking.
