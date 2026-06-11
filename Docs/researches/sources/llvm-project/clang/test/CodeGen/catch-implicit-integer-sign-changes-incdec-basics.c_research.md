# Research: sources/llvm-project/clang/test/CodeGen/catch-implicit-integer-sign-changes-incdec-basics.c

Source group: `group-005760-ee3a5b473ffb`
Grouped report: `Docs/researches/groups/group-005760-ee3a5b473ffb_research.md`

## `sources/llvm-project/clang/test/CodeGen/catch-implicit-integer-sign-changes-incdec-basics.c`
- Purpose: smoke test that prefix/postfix `++` and `--` on small integer types trigger implicit sign-change instrumentation because the arithmetic is done in promoted `int` and then converted back.
- Important symbols/configuration: `RUN:` line uses recover mode; `@[[INT]]`, `@[[UNSIGNED_SHORT]]`, `@[[SHORT]]`, `@[[UNSIGNED_CHAR]]`, `@[[SIGNED_CHAR]]` confirm emitted type descriptors; `t0` through `t15` cover unsigned/signed short and unsigned/signed char across postfix/prefix inc/dec.
- Dependencies/integration role: FileCheck here only asserts that each function emits one `__ubsan_handle_implicit_conversion` call at the line-marked mutation site. It complements the more detailed IR file by broadening type coverage.
- Risks: this is intentionally shallow coverage. It does not validate exact promotion/truncation IR, trap vs recover behavior, or control-flow shape, so regressions could still hide behind a matching call count.
- Study notes: every case is positive because the checked conversion is the store-back into the original narrow type, not the arithmetic itself. Operator form matters only for value result semantics, not for whether the sanitizer is needed.
