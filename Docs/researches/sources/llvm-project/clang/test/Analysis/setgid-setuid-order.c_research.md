# Research: sources/llvm-project/clang/test/Analysis/setgid-setuid-order.c

Source group: `group-005046-e97b1e3cfdb4`
Grouped report: `Docs/researches/groups/group-005046-e97b1e3cfdb4_research.md`

## `sources/llvm-project/clang/test/Analysis/setgid-setuid-order.c`
Purpose: semantic coverage for the `setuid(getuid())` before `setgid(getgid())` anti-pattern, plus reset/non-reset cases. Important symbols are the full uid/gid API family (`set[e|re|res][ug]id`), helpers returning other values, and cases around error checks, unknown calls, and `AT_FDCWD`-style exceptions not applicable here. Integration role is state tracking across privilege-drop sequences; study note: several comments document intentional non-coverage and future clang-tidy ideas.
