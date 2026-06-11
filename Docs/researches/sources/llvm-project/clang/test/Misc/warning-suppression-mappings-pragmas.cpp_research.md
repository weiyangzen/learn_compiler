# Research: sources/llvm-project/clang/test/Misc/warning-suppression-mappings-pragmas.cpp

Source group: `group-005837-b2d8e800bf38`
Grouped report: `Docs/researches/groups/group-005837-b2d8e800bf38_research.md`

## `sources/llvm-project/clang/test/Misc/warning-suppression-mappings-pragmas.cpp`
Precedence test: warning-suppression mapping should suppress one `format_err(x)` call, but pragma push/warning must re-enable the warning for the next call. Important symbol is `format_err` with `__format__` attribute. Risk/study: validates diagnostic-state stack semantics over mapping files.
