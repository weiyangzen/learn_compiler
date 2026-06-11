# Research: sources/llvm-project/clang/test/Analysis/virtualcall-plist.cpp

Source group: `group-005049-6cd9a339d455`
Grouped report: `Docs/researches/groups/group-005049-6cd9a339d455_research.md`

## `sources/llvm-project/clang/test/Analysis/virtualcall-plist.cpp`
- `Purpose:` Validates plist payload differences between pure and impure virtual-call checkers.
- `Key symbols/config:` `S::S()` calls both virtual `foo()` and pure virtual `bar()`, and FileCheck matches checker names/messages in plist output.
- `Dependencies/integration:` Runs with `cplusplus.PureVirtualCall`, `optin.cplusplus.VirtualCall`, and both together.
- `Risks/study notes:` The file guards the diagnostic classification boundary between UB on pure virtual calls and dispatch-bypass warnings on ordinary virtual calls.
