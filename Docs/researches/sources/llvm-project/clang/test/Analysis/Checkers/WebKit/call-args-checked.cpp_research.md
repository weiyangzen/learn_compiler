# Research: sources/llvm-project/clang/test/Analysis/Checkers/WebKit/call-args-checked.cpp

Source group: `group-005034-1e2ff6045271`
Grouped report: `Docs/researches/groups/group-005034-1e2ff6045271_research.md`

## `sources/llvm-project/clang/test/Analysis/Checkers/WebKit/call-args-checked.cpp`
Purpose: smaller `UncheckedCallArgsChecker` suite covering raw-return warnings, checked wrappers (`CheckedPtr`, `CheckedRef`), member access, default arguments, checked assignment, and move-only rvalue forwarding.  
Key symbols/deps: `makeObj`, `makeObjChecked`, `WrapperObj`, `std::move`, `WTF::move`; study note is that the file distinguishes safe extraction from checked guardians from unsafe direct/raw/member-origin uses.
