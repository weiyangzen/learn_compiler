# Research: sources/llvm-project/clang/test/CodeGen/attr-disable-sanitizer-instrumentation.c

Source group: `group-005752-f818df424cae`
Grouped report: `Docs/researches/groups/group-005752-f818df424cae_research.md`

## `sources/llvm-project/clang/test/CodeGen/attr-disable-sanitizer-instrumentation.c`
- Purpose: Minimal attribute-presence test for `disable_sanitizer_instrumentation`.
- Important symbols/configuration: `t1` is annotated and should carry the LLVM function attribute; `t2` is unannotated and should not.
- Dependencies: `%clang_cc1` emits LLVM IR with limited debug info; `FileCheck` only inspects attribute presence/absence.
- Integration role: Serves as a smoke test that the frontend maps the source attribute onto the IR function attribute exactly where requested.
- Risks: Very small surface, but a regression here would disable an important opt-out mechanism used by sanitizer-sensitive runtime/helper code.
- Study notes: This is a direct attribute-lowering check, not a behavioral sanitizer test.
