# Research: sources/llvm-project/clang/test/Analysis/virtualcall-fixits.cpp

Source group: `group-005049-6cd9a339d455`
Grouped report: `Docs/researches/groups/group-005049-6cd9a339d455_research.md`

## `sources/llvm-project/clang/test/Analysis/virtualcall-fixits.cpp`
- `Purpose:` Verifies fix-it hints for virtual-call-during-construction diagnostics.
- `Key symbols/config:` `S::S()` calls `foo()`; expected fix-it inserts `S::` to make the non-virtual dispatch explicit.
- `Dependencies/integration:` Uses `optin.cplusplus.VirtualCall:ShowFixIts=true` and checks both text output and plist fixit payloads.
- `Risks/study notes:` This is about diagnostic UX stability as much as semantic correctness.
