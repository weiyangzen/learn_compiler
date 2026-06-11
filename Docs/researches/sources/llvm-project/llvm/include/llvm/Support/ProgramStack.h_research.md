# Research: sources/llvm-project/llvm/include/llvm/Support/ProgramStack.h

Source group: `group-006236-e0573864522b`
Grouped report: `Docs/researches/groups/group-006236-e0573864522b_research.md`

## `sources/llvm-project/llvm/include/llvm/Support/ProgramStack.h`
- Purpose: exposes stack-introspection and “run on a fresh stack” helpers.
- Key symbols: `getStackPointer`, `getDefaultStackSize`, `runOnNewStack`, plus templated overload that captures and returns non-void results through `std::optional`.
- Dependencies/integration/risk: depends on `function_ref`; implementation is elsewhere and may use split stacks or a new thread. Risk: execution context changes, so thread-local state, debugger behavior, and function-capture lifetimes deserve attention when using `runOnNewStack`.
