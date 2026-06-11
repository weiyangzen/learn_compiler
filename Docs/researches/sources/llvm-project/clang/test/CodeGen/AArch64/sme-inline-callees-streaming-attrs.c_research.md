# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sme-inline-callees-streaming-attrs.c

Source group: `group-005113-197c29512b35`
Grouped report: `Docs/researches/groups/group-005113-197c29512b35_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sme-inline-callees-streaming-attrs.c`
- Purpose: tests which callees can be inlined into callers with different SME streaming modes, and which must remain as calls.
- Important symbols/config: dual test modes via `flatten` or statement-level `[[clang::always_inline]]`; callees cover normal, streaming-compatible, streaming, locally-streaming, and `__arm_new("za"/"zt0")`.
- Dependencies/integration: AArch64 SME/SMe2 CodeGen test with exact call-sequence checks in the resulting `caller*` functions.
- Risks/study notes: inlining legality depends on mode compatibility and ZA/ZT0 state creation; the study value is comparing which `was_inlined()` bodies appear directly and which functions remain explicit calls because their mode/state cannot be merged safely.
