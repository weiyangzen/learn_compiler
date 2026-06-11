# Research: sources/llvm-project/clang/test/CodeGenCXX/windows-x86-swiftcall.cpp

Source group: `group-005797-331e8e652085`
Grouped report: `Docs/researches/groups/group-005797-331e8e652085_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/windows-x86-swiftcall.cpp`
Purpose: verify Swift calling convention lowering for nontrivial C++ parameters on Windows x86_64, specifically that Swift avoids Windows x86-style `inalloca`. Important symbols are `NonTrivial`, `receiveNonTrivial`, `passNonTrivial`, and attributes `swiftcall`, `swift_indirect_result`, `swift_error_result`, `swift_context`. Dependencies are Clang’s Swift ABI lowering on Windows. Study note: the key ABI point is indirect passing via a normal pointer parameter without `stacksave`/`inalloca`.
