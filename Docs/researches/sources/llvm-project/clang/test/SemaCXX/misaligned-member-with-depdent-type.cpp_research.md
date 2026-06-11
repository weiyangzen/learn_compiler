# Research: sources/llvm-project/clang/test/SemaCXX/misaligned-member-with-depdent-type.cpp

Source group: `group-006074-511779539651`
Grouped report: `Docs/researches/groups/group-006074-511779539651_research.md`

## `sources/llvm-project/clang/test/SemaCXX/misaligned-member-with-depdent-type.cpp`
- `Purpose / integration`: Regression around packed anonymous structs with templates performing casts from possibly-misaligned members.
- `Key points`: First anonymous packed struct templates cast `&options` to dependent types; second anonymous packed struct intentionally contains invalid syntax and should produce stable errors. The file is more about not crashing on dependent casts in packed-member contexts than about warnings.
