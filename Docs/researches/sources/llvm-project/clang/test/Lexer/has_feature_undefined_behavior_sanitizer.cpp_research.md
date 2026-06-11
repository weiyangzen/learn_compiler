# Research: sources/llvm-project/clang/test/Lexer/has_feature_undefined_behavior_sanitizer.cpp

Source group: `group-005836-e5a8f6fca53e`
Grouped report: `Docs/researches/groups/group-005836-e5a8f6fca53e_research.md`

## `sources/llvm-project/clang/test/Lexer/has_feature_undefined_behavior_sanitizer.cpp`
- Purpose/integration: preprocessor regression test for fine-grained `__has_feature(*_sanitizer)` support under many `-fsanitize=` modes, including the global `undefined_behavior_sanitizer` bit and the suppressor flag `-fsanitize-ignore-for-ubsan-feature=*`; depends on `%clang -E`, `FileCheck`, and `x86-registered-target`.
- Risks/study notes: object-size is explicitly tested only with `-O2`, shift has split and aggregate feature bits, and the “ignore” flag must suppress only the matching feature while leaving unrelated sanitizer checks enabled.
