# Research: sources/llvm-project/clang/include/clang/AST/ASTDumper.h

Source group: `group-004762-91e7f7fbcf50`
Grouped report: `Docs/researches/groups/group-004762-91e7f7fbcf50_research.md`

## `sources/llvm-project/clang/include/clang/AST/ASTDumper.h`
- Purpose: declares the text AST dumper built on the generic AST traversal framework.
- Important symbols: `ASTDumper`, `dumpInvalidDeclContext`, `dumpLookups`, `dumpTemplateDeclSpecialization`, `dumpTemplateDecl`, and template/class/var template visit hooks.
- Dependencies: `ASTNodeTraverser`, `TextNodeDumper`, `SourceManager`.
- Integration role: bridges traversal and human-readable output; `TextNodeDumper` is the formatting delegate while `ASTDumper` orchestrates traversal-specific behavior.
- Risks: dumping behavior is split across traversal and delegate layers, so understanding output requires both this class and `TextNodeDumper`/`ASTNodeTraverser`.
- Study notes: constructors support either full-context dumping or reduced dumping without an `ASTContext`, which hints at multiple dump modes.
