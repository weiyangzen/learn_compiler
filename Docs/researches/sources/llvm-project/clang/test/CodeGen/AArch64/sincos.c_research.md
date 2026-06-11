# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sincos.c

Source group: `group-005113-197c29512b35`
Grouped report: `Docs/researches/groups/group-005113-197c29512b35_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sincos.c`
- Purpose: checks when Clang folds `sincos`/`sincospi` calls and builtins into LLVM intrinsics versus preserving libc calls.
- Important symbols/config: probes `float`, `double`, and `long double` variants; modes are default `-O1`, `-fmath-errno`, and `-ffp-exception-behavior=strict`.
- Dependencies/integration: relies on LLVM intrinsics `llvm.sincos.*` and `llvm.sincospi.*`; `FileCheck` also verifies alias metadata on the two output stores.
- Risks/study notes: behavior is sensitive to floating-point semantics; key takeaway is that errno/strict FP block intrinsic formation, while relaxed mode emits paired intrinsic results and decorates stores with alias/noalias scopes.
