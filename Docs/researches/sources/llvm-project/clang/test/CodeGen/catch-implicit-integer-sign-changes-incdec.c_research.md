# Research: sources/llvm-project/clang/test/CodeGen/catch-implicit-integer-sign-changes-incdec.c

Source group: `group-005760-ee3a5b473ffb`
Grouped report: `Docs/researches/groups/group-005760-ee3a5b473ffb_research.md`

## `sources/llvm-project/clang/test/CodeGen/catch-implicit-integer-sign-changes-incdec.c`
- Purpose: detailed IR-shape regression for increment/decrement instrumentation, contrasting unsanitized and sanitized lowering for `unsigned short` and `signed short`.
- Important symbols/configuration: multiple `RUN:` lines cover plain IR plus no-recover, recover, and trap sanitizer modes. `CHECK-NOSANITIZE` validates direct `i16` arithmetic, while `CHECK-SANITIZE*` validates promotion to `i32`, truncation back to `i16`, sign-check branches, handler calls, and unreachable/recovery edges. Functions `t0`-`t7` cover postfix/prefix `++/--`.
- Dependencies/integration role: this is the precision companion to `incdec-basics.c`. It proves that the frontend inserts instrumentation around the implicit narrowing conversion created by integer promotions, and that postfix/prefix return-value differences survive alongside the sanitizer code.
- Risks: the FileCheck sequences are tightly bound to current IR structure, local variable naming, and branch layout, so harmless CodeGen rewrites can cause churn. Only `short` cases are covered here; `char` variants are delegated to the basics file.
- Study notes: unsigned-short checks only need the promoted result to stay non-negative before truncation. Signed-short checks compare promoted-result sign with truncated-result sign. The postfix cases return the pre-update value; the prefix cases return the demoted updated value, and the checks make that distinction explicit.
