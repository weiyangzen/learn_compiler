# Research: sources/llvm-project/clang/include/clang/Tooling/Syntax/Syntax.td

Source group: `group-004818-1edfd6f72e5c`
Grouped report: `Docs/researches/groups/group-004818-1edfd6f72e5c_research.md`

## `sources/llvm-project/clang/include/clang/Tooling/Syntax/Syntax.td`
- Purpose: meta-model for syntax node generation, defining archetypes and grammar constraints rather than concrete language nodes.
- Important symbols: `Syntax`, `Optional`, `AnyToken`, `Token`, `Keyword`, `NodeType`, `External`, `Alternatives`, `Unconstrained`, `Role`, `Sequence`.
- Dependencies: pure TableGen schema layer consumed by `Nodes.td`.
- Integration role: establishes the generation vocabulary that CMake/TableGen use to produce syntax node declarations and type relationships.
- Risks/study notes: explicitly missing a list archetype (`FIXME: add list archetype`), so current list support is partly hand-authored elsewhere. Sequence invariants record role/type expectations but comments note not all invariants are enforced.
