# Research: sources/llvm-project/clang/test/CodeGenCXX/trivial-auto-var-init-attribute.cpp

Source group: `group-005795-38818f3b06b9`
Grouped report: `Docs/researches/groups/group-005795-38818f3b06b9_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/trivial-auto-var-init-attribute.cpp`
Tests that `[[clang::uninitialized]]` and `#pragma clang attribute` opt-outs suppress trivial automatic variable initialization even when global mode is `zero` or `pattern`. The check relies on absence of init-related annotations around local allocas. This guards the contract that explicit opt-out beats the global hardening setting.
