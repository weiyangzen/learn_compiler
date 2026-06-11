# Research: sources/llvm-project/clang/lib/AST/ByteCode/Record.h

Source group: `group-004825-c6092493b605`
Grouped report: `Docs/researches/groups/group-004825-c6092493b605_research.md`

## `sources/llvm-project/clang/lib/AST/ByteCode/Record.h`
Defines the `Record` metadata schema used for structs/classes/unions in the interpreter. It stores `Field`, `Base`, and virtual-base lists, size accounting, union flags, pointer-field summaries, and lookup maps from declarations to base metadata.

Important symbols are `Field::Offset`, `Base::Offset`, `getSize`, `getFullSize`, `hasPtrField`, `fields()`, `bases()`, and `virtual_bases()`. Dependencies are AST declaration types and LLVM containers.

Integration role: `Record` is the descriptor payload for composite object layout used by `Pointer`, `Program`, member-pointer resolution, and bitcast traversal. Risks/study notes: offsets here are interpreter-layout offsets, not automatically the same as AST object-representation byte offsets, so callers often need `ASTRecordLayout` too.
