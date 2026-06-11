# Research: sources/llvm-project/clang/include/clang/Driver/Tool.h

Source group: `group-004800-93771277d7f9`
Grouped report: `Docs/researches/groups/group-004800-93771277d7f9_research.md`

## `sources/llvm-project/clang/include/clang/Driver/Tool.h`
- Purpose: abstract interface for concrete compilation tools selected by a `ToolChain`.
- Important symbols: `Tool` stores name, short name, and owning `ToolChain`; capability predicates cover integrated assembler/backend, IR emission, preprocessing, link/dsymutil role, diagnostics quality. Core APIs are `ConstructJob` and `ConstructJobMultipleOutputs`.
- Dependencies/integration: `ToolChain::SelectTool` picks a `Tool`; tools lower `JobAction`s into `Command`s added to `Compilation`.
- Risks: default `ConstructJobMultipleOutputs` assumes single-output semantics, so multi-output tools must override correctly.
- Study notes: this is the abstraction boundary between target policy and concrete command construction.
