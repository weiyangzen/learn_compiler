# Research: sources/llvm-project/clang/test/AST/ast-dump-records.c

Source group: `group-005028-71404d51c3e4`
Grouped report: `Docs/researches/groups/group-005028-71404d51c3e4_research.md`

## `sources/llvm-project/clang/test/AST/ast-dump-records.c`
- Purpose: text AST-dump coverage for C records/unions, including serialization via PCH and re-dump with `-ast-dump-all`.
- Important symbols/config: forward decls `A/B/E/F`; definitions `A/C/D/E/G`; `RUN` pipeline normalizes PCH noise with `sed`; checks focus on `RecordDecl`, `FieldDecl`, `ConstantExpr`, `IntegerLiteral`, `IndirectFieldDecl`.
- Dependencies: C mode cc1 AST dump, PCH emit/load, `FileCheck`, `sed`.
- Integration role: verifies the C AST printer’s handling of bit-fields, unnamed bit-fields, anonymous struct/union members, implicit anonymous container fields, and flexible array members.
- Risks: line-relative `CHECK-NEXT` chains are sensitive to any printer wording change; serialization path can diverge subtly from direct parse output.
- Study notes: unlike the C++ variants, records are plain `RecordDecl` without `DefinitionData`; the anonymous union/struct checks are the clearest place to study how `IndirectFieldDecl` is printed in C.
