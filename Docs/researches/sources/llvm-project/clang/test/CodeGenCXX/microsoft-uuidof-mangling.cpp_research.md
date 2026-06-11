# Research: sources/llvm-project/clang/test/CodeGenCXX/microsoft-uuidof-mangling.cpp

Source group: `group-005791-4fdc352ebf46`
Grouped report: `Docs/researches/groups/group-005791-4fdc352ebf46_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/microsoft-uuidof-mangling.cpp`
Purpose: verifies mangling of `__uuidof` in template non-type args and `decltype` expressions, including ABI compatibility differences between Clang 11 and 12 spellings. Key symbols are `UUIDTest`, `UUIDTestTwo`, `test_uuidofType`, `test_uuidofExpr`, and `test_uuidofExpr2`, with versioned `CHECK-V11/V12` expectations. Dependencies/integration: targets mangling only, not semantic GUID value creation. Risks/study notes: very sensitive to ABI compatibility flags; good reference for how `__uuidof` expression forms get encoded in mangled names.
