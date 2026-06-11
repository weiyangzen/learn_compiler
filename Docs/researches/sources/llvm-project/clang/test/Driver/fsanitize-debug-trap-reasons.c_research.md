# Research: sources/llvm-project/clang/test/Driver/fsanitize-debug-trap-reasons.c

Source group: `group-005809-9339364a6619`
Grouped report: `Docs/researches/groups/group-005809-9339364a6619_research.md`

## `sources/llvm-project/clang/test/Driver/fsanitize-debug-trap-reasons.c`
Tests forwarding of `-fsanitize-debug-trap-reasons={none,basic,detailed}` when UBSan trap mode is active, plus unused-argument warnings when UBSan is absent. Invalid values are intentionally passed through for frontend rejection, so the study note is that validation is split between driver and frontend.
