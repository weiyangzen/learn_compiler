# Research: sources/llvm-project/clang/test/SemaCXX/attr-no-sanitize-address.cpp

Source group: `group-006063-8554e8880875`
Grouped report: `Docs/researches/groups/group-006063-8554e8880875_research.md`

## `sources/llvm-project/clang/test/SemaCXX/attr-no-sanitize-address.cpp`
Purpose: verify `no_sanitize_address` support discovery, alternate spellings, zero-argument requirement, and function-only appertainment. It integrates as a small subject-check test for address-sanitizer disabling attributes; main risk is incorrect acceptance on locals, fields, classes, or parameters.
