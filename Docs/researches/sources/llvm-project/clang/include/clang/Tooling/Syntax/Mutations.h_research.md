# Research: sources/llvm-project/clang/include/clang/Tooling/Syntax/Mutations.h

Source group: `group-004818-1edfd6f72e5c`
Grouped report: `Docs/researches/groups/group-004818-1edfd6f72e5c_research.md`

## `sources/llvm-project/clang/include/clang/Tooling/Syntax/Mutations.h`
- Purpose: declares high-level mutation APIs over syntax trees plus conversion back to textual replacements.
- Important symbols: `computeReplacements(...)` and `removeStatement(...)`.
- Dependencies: `tooling::Replacements`, `TokenBufferTokenManager`, `TranslationUnit`, and mutable syntax node classes.
- Integration role: mutation layer atop `Tree`/`Nodes`, intended to transform syntax trees and then serialize changes as source edits.
- Risks/study notes: `removeStatement` requires `S->canModify() == true`; modifiability is a core guardrail likely tied to macro boundaries and range mapping correctness.
