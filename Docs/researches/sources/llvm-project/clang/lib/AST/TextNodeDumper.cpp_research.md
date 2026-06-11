# Research: sources/llvm-project/clang/lib/AST/TextNodeDumper.cpp

Source group: `group-004839-5db051f49b78`
Grouped report: `Docs/researches/groups/group-004839-5db051f49b78_research.md`

## `sources/llvm-project/clang/lib/AST/TextNodeDumper.cpp`
- Purpose: implements detailed text dumping for AST nodes, including comments, attributes, template arguments, statements, expressions, declarations, types, APValues, OpenMP/OpenACC nodes, and HLSL-specific nodes.
- Important symbols: `TextNodeDumper` constructors and overloaded `Visit` methods for `Comment`, `Attr`, `TemplateArgument`, `Stmt`, `Type`, `QualType`, `TypeLoc`, `Decl`, `APValue`, clauses, and many concrete AST subclasses. Key helpers include `dumpPreviousDecl`, `dumpAPValueChildren`, `dumpPointer`, `dumpLocation`, `dumpSourceRange`, `dumpBareType`, `dumpBareDeclRef`, `dumpDeclRef`, `dumpTemplateArgument`, `dumpTemplateName`, `dumpBareTemplateName`, `dumpNestedNameSpecifier`, and `printFPOptions`.
- Dependencies/configuration: depends on `ASTContext`, `SourceManager`, `PrintingPolicy`, comment command traits, many AST node headers, and LLVM formatting helpers. Output coloring is controlled by `ShowColors`; location output depends on an available `SourceManager`.
- Integration role: this is the human-facing AST inspection layer used by Clang dump utilities. It enriches raw tree traversal with semantic flags such as value category, linkage, template specialization kind, exception specs, constexpr values, OpenMP/OpenACC clause details, and APValue contents.
- Risks: very large manual visitor coverage means new AST kinds can easily be under-described until explicitly added. Some areas are intentionally incomplete or shallow, such as template-name dumping for overloaded/assumed/subst-pack cases and the note about missing interesting `TypeLoc` overrides. Output is stateful for location compression (`LastLocFilename` / `LastLocLine`) and optimized for readability rather than stable machine parsing.
- Study notes: start with the generic `Visit(const Stmt *)`, `Visit(const Type *)`, `Visit(const Decl *)`, and `Visit(const APValue &, QualType)` paths; most specialized visitors append metadata onto those common baselines rather than redefining traversal.
