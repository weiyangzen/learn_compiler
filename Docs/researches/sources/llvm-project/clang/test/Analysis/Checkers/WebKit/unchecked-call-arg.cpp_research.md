# Research: sources/llvm-project/clang/test/Analysis/Checkers/WebKit/unchecked-call-arg.cpp

Source group: `group-005034-1e2ff6045271`
Grouped report: `Docs/researches/groups/group-005034-1e2ff6045271_research.md`

## `sources/llvm-project/clang/test/Analysis/Checkers/WebKit/unchecked-call-arg.cpp`
Purpose: focused `UncheckedCallArgsChecker` test for a custom checked-pointer-capable base rather than the shared mocks.  
Key symbols/deps: `CanMakeCheckedPtrBase`, `CanMakeCheckedPtr`, `CheckedObject`, `provide()->doWork()`, and by-value temporary `CheckedObject()` to `const CheckedObject&`; study note is capability inference from `incrementCheckedPtrCount`/`decrementCheckedPtrCount` methods.
