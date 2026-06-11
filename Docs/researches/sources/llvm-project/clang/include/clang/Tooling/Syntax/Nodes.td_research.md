# Research: sources/llvm-project/clang/include/clang/Tooling/Syntax/Nodes.td

Source group: `group-004818-1edfd6f72e5c`
Grouped report: `Docs/researches/groups/group-004818-1edfd6f72e5c_research.md`

## `sources/llvm-project/clang/include/clang/Tooling/Syntax/Nodes.td`
- Purpose: TableGen source defining the syntax node catalog and grammar-shaped child-role metadata.
- Important symbols/config: declares external nodes (`Statement`, `Declaration`, etc.), `Sequence` nodes like `ParenExpression`, `CallExpression`, `IdExpression`, `MemberExpression`, literal-node variants, and unconstrained name-specifier variants.
- Dependencies: includes `Syntax.td`; generated outputs feed `Nodes.inc` and `NodeClasses.inc`.
- Integration role: declarative schema for generated node lists/classes and role/type expectations in fixed-child sequence nodes.
- Risks/study notes: still hybrid with hand-written code; comments say migration is incomplete. Some definitions contain FIXME notes, e.g. string literals should really be lists of tokens, so consumers should not assume grammar coverage is final.
