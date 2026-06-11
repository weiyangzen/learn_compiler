# Research: sources/llvm-project/llvm/include/llvm/Transforms/Utils/ProfileVerify.h

Source group: `group-006247-7a5b6a7e3f2a`
Grouped report: `Docs/researches/groups/group-006247-7a5b6a7e3f2a_research.md`

## `sources/llvm-project/llvm/include/llvm/Transforms/Utils/ProfileVerify.h`
Purpose: test-oriented passes to inject and verify `MD_prof` metadata preservation. Important symbols: `ProfileInjectorPass` and `ProfileVerifierPass`; the latter is module-facing but internally uses a private function-level `run`. Dependencies include pass manager types, `DenseSet<const Function*>`, and analysis headers. Risk/study note: this is not production optimization logic; it exists to catch accidental metadata drops across transforms.
