# Research: sources/llvm-project/clang/test/Sema/pragma-export-failing.c

Source group: `group-006056-8e97418c9a1a`
Grouped report: `Docs/researches/groups/group-006056-8e97418c9a1a_research.md`

## `sources/llvm-project/clang/test/Sema/pragma-export-failing.c`
z/OS extension failure cases for `#pragma export` in C, gated by `systemz-registered-target` and `-fzos-extensions`. It checks unresolved names, static/internal-linkage rejection, visibility mismatch errors, “must appear before definition”, and file-scope-only enforcement. This is a semantic policy test for z/OS symbol export rules; fragile areas are declaration lookup timing and linkage classification.
