# Research: sources/llvm-project/clang/test/Parser/recovery.cpp

Source group: `group-006021-96852bca899e`
Grouped report: `Docs/researches/groups/group-006021-96852bca899e_research.md`

## `sources/llvm-project/clang/test/Parser/recovery.cpp`
- Purpose: extensive C++ parser recovery and typo-fix testbed.
- Key details: covers garbage tokens, inline namespace reopening, typoed `extern`, broken class definitions, missing semicolons after class/enum/union/template declarations, invalid `::` after non-scoped enumerators/values, malformed nested-name specifiers, anonymous/global-scope specifier errors, and more recent GH regressions around trailing commas in calls/initializers.
- Integration/risk/study notes: major recovery corpus; useful for studying how Clang keeps scopes, templates, and typo correction stable after syntax damage.
