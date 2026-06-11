# Research: sources/llvm-project/clang/test/Analysis/Checkers/WebKit/uncounted-members.cpp

Source group: `group-005034-1e2ff6045271`
Grouped report: `Docs/researches/groups/group-005034-1e2ff6045271_research.md`

## `sources/llvm-project/clang/test/Analysis/Checkers/WebKit/uncounted-members.cpp`
Purpose: primary `webkit.NoUncountedMemberChecker` suite for ref-countable raw members, references, unions, templates, system-header suppression, and double-pointer containment.  
Key symbols/deps: `RefCountable*`, `RefCountable&`, `RefPtr`, `Ref`, `MemberVariable` in system header, `[[clang::suppress]]`; study note is declaration-time classification, including `T**` members that indirectly store raw ref-countable pointers.
