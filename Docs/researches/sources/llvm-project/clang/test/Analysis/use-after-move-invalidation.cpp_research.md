# Research: sources/llvm-project/clang/test/Analysis/use-after-move-invalidation.cpp

Source group: `group-005049-6cd9a339d455`
Grouped report: `Docs/researches/groups/group-005049-6cd9a339d455_research.md`

## `sources/llvm-project/clang/test/Analysis/use-after-move-invalidation.cpp`
- `Purpose:` Regression suite for move-state invalidation after opaque calls.
- `Key symbols/config:` `Foo::testOpaqueMemberFun()` shows opaque member calls clear region state; `testOpaqueFreeFun()` shows opaque free functions do not; standalone tests cover repeated moves of ordinary objects and pass-by-ref invalidation.
- `Dependencies/integration:` Uses `cplusplus.Move` and `std::unique_ptr` from the simulator header.
- `Risks/study notes:` The contrast between smart-pointer nullness and generic moved-from state is deliberate and important.
