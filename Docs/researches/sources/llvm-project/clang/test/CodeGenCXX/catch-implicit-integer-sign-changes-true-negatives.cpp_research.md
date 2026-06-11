# Research: sources/llvm-project/clang/test/CodeGenCXX/catch-implicit-integer-sign-changes-true-negatives.cpp

Source group: `group-005782-3e53439eb61b`
Grouped report: `Docs/researches/groups/group-005782-3e53439eb61b_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/catch-implicit-integer-sign-changes-true-negatives.cpp`
- Purpose: UBSan regression suite for sign-change cases that should not be instrumented.
- Key pieces: `no_sanitize`-annotated functions `ignorelist_*`, explicit cast variants, functional casts, and `static_cast` variants inside `extern "C"`.
- Integration / risks / study notes: verifies sanitizer filtering honors `integer`, `implicit-conversion`, and exact `implicit-integer-sign-change` categories, while explicit casts remain true negatives; main risk is accidental sanitizer over-instrumentation.
