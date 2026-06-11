# Research: sources/llvm-project/llvm/examples/OrcV2Examples/LLJITWithLazyReexports/LLJITWithLazyReexports.cpp

Source group: `group-006146-8cc8f6059c61`
Grouped report: `Docs/researches/groups/group-006146-8cc8f6059c61_research.md`

## `sources/llvm-project/llvm/examples/OrcV2Examples/LLJITWithLazyReexports/LLJITWithLazyReexports.cpp`
Implements custom laziness using `createLocalIndirectStubsManagerBuilder`, `createLocalLazyCallThroughManager`, `lazyReexports`, and an IR transform that logs modules when they materialize. The important configuration detail is the `_body` renaming of real functions versus exported lazy aliases; risks are the extra indirection machinery and symbol-name discipline required to avoid alias/body collisions.
