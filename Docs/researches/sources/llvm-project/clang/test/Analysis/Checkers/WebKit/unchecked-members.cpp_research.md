# Research: sources/llvm-project/clang/test/Analysis/Checkers/WebKit/unchecked-members.cpp

Source group: `group-005034-1e2ff6045271`
Grouped report: `Docs/researches/groups/group-005034-1e2ff6045271_research.md`

## `sources/llvm-project/clang/test/Analysis/Checkers/WebKit/unchecked-members.cpp`
Purpose: `alpha.webkit.NoUncheckedPtrMemberChecker` suite for raw member declarations to checked-pointer-capable types.  
Key symbols/deps: raw pointer/reference fields, templated structs/unions, double-pointer containment, `[[clang::suppress]]`, safe `CheckedPtr`/`CheckedRef`; study note is the checker targets declarations, not uses, and also flags container members like `CheckedObj**`.
