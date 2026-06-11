# Research: sources/llvm-project/clang/test/SemaCXX/attr-pointer-field-protection.cpp

Source group: `group-006063-8554e8880875`
Grouped report: `Docs/researches/groups/group-006063-8554e8880875_research.md`

## `sources/llvm-project/clang/test/SemaCXX/attr-pointer-field-protection.cpp`
Purpose: gate `[[clang::pointer_field_protection]]` behind `-fexperimental-allow-pointer-field-protection-attr`. Integration role is feature-flag enforcement: disabled mode must error, enabled mode must accept cleanly.
