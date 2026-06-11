# Research: sources/llvm-project/clang/test/Modules/unused-global-init.cpp

Source group: `group-005841-138995ee7dca`
Grouped report: `Docs/researches/groups/group-005841-138995ee7dca_research.md`

## `sources/llvm-project/clang/test/Modules/unused-global-init.cpp`
- Purpose: checks whether global initializers from modules are emitted based on actual module import/use, including transitive PCM imports.
- Important symbols/configuration: build steps create `init.pcm`, `unused.pcm`, and `used.pcm`; runtime probe is whether IR contains a call to `_ZN4InitC` under macros `INIT`, `OTHER`, `USED`, `UNUSED`.
- Dependencies/integration: uses `Inputs/unused-global-init` headers and explicit `-fmodule-file` loading; comments distinguish textual-include behavior from PCM behavior.
- Risks/study notes: directly ABI/codegen relevant because over-eager init emission changes startup behavior, while missing init emission breaks semantics.
