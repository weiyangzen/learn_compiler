# Research: sources/llvm-project/clang/test/CodeGen/regcall.c

Source group: `group-005774-3bb178e3e5ce`
Grouped report: `Docs/researches/groups/group-005774-3bb178e3e5ce_research.md`

## `sources/llvm-project/clang/test/CodeGen/regcall.c`
Purpose: broad ABI/codegen regression suite for `__regcall` on x86/x86_64 Windows/Linux, checking emitted LLVM IR signatures under four triples. Important symbols are the `v1`-`v14`, `hfa*`, `hva*`, `odd_size_hva`, and `ret_reg_reused` cases plus aggregates like `HFA4`, `HVA4`, `LongDouble`, and flexible/empty structs; `FileCheck` verifies direct/coerced/byval passing, `inreg`, `signext`, `dead_on_return`, HFA/HVA classification, and return lowering. Dependencies are Clang cc1, `FileCheck`, and `<xmmintrin.h>` for `__m128`; integration role is to pin the ABI contract of Clang’s x86 regcall lowering against platform-specific rules. Risk/study notes: this file is dense because small layout differences change calling convention decisions, especially empty structs, long double, Linux vs Windows sign/aggregate rules, register budget exhaustion for HFAs/HVAs, and reuse of return registers.
