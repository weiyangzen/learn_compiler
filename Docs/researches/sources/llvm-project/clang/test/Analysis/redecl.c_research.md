# Research: sources/llvm-project/clang/test/Analysis/redecl.c

Source group: `group-005045-4f4465489b93`
Grouped report: `Docs/researches/groups/group-005045-4f4465489b93_research.md`

## `sources/llvm-project/clang/test/Analysis/redecl.c`
Purpose: XFAIL regression for constant-value propagation across redeclaration/definition order. It expects the analyzer to prove `extInt == 2` despite the definition appearing after use.

Important symbols/configuration: `clang_analyzer_eval(extInt == 2)` is the only semantic check; `extern const int extInt = 2;` supplies the later definition. `// XFAIL: *` marks the behavior as currently broken across all targets/configs.

Dependencies/integration role: depends only on the core/debug analyzer path. It documents a missing or unstable feature in handling tentative external constants during analysis.

Risks/study notes: because it is globally XFAILed, it is better read as a backlog item than a stable contract. Any future pass would likely need improved cross-decl initialization visibility.
