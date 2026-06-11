# Research: sources/llvm-project/clang/include/clang/Tooling/Syntax/CMakeLists.txt

Source group: `group-004818-1edfd6f72e5c`
Grouped report: `Docs/researches/groups/group-004818-1edfd6f72e5c_research.md`

## `sources/llvm-project/clang/include/clang/Tooling/Syntax/CMakeLists.txt`
- Purpose: drives TableGen generation for syntax node metadata/class declarations.
- Important configuration: generates `Nodes.inc` with `-gen-clang-syntax-node-list` and `NodeClasses.inc` with `-gen-clang-syntax-node-classes`, both from `Nodes.td`.
- Dependencies: build-time dependency on `clang_tablegen` and the `Nodes.td` schema.
- Integration role: generated `.inc` files are included by `Nodes.h`; enum members and generated node classes must stay aligned with the hand-written hierarchy.
- Risks/study notes: any `Nodes.td` change is ABI/source-shaping for downstream includes. Broken generation would desynchronize `NodeKind` ranges and `classof` logic.
