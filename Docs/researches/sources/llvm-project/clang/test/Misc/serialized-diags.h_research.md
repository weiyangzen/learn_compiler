# Research: sources/llvm-project/clang/test/Misc/serialized-diags.h

Source group: `group-005837-b2d8e800bf38`
Grouped report: `Docs/researches/groups/group-005837-b2d8e800bf38_research.md`

## `sources/llvm-project/clang/test/Misc/serialized-diags.h`
Intentionally broken included header defining `char *badStr = 1;` to force include-origin diagnostics in the parent test. Role is cross-file source-location coverage. Risk/study: do not “fix” it; the bug is required.
