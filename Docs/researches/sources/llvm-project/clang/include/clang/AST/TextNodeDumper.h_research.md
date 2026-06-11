# Research: sources/llvm-project/clang/include/clang/AST/TextNodeDumper.h

Source group: `group-004775-11775e36ed06`
Grouped report: `Docs/researches/groups/group-004775-11775e36ed06_research.md`

## `sources/llvm-project/clang/include/clang/AST/TextNodeDumper.h`
Purpose: declaration of Clang’s text AST dumper for nodes and related semantic objects, plus the tree-formatting helper it builds on.

Important symbols/configuration:
- `TextTreeStructure` manages indentation and deferred sibling emission via `Pending`, `TopLevel`, `FirstChild`, and `Prefix`.
- `AddChild` handles top-level special-casing and tree glyph emission.
- `TextNodeDumper` inherits many visitor bases:
  - comment, attr, template argument, stmt, type, typeloc, decl.
- Holds output/context state: `OS`, `ShowColors`, last printed file/line, optional `ASTContext`, `SourceManager`, `PrintingPolicy`, `CommandTraits`.
- Exposes `Visit(...)` overloads for many node categories and numerous specialized `VisitX` hooks for concrete AST classes.
- Includes generated attr dumping via `AttrTextNodeDump.inc`.
- Utility dump methods cover locations, ranges, types, template names/args, decl refs, `APValue`, linkage, access specifiers, etc.

Dependencies:
- Depends on broad AST surface area: visitors for attrs/decls/stmts/types/comments, `StmtVisitor.h`, `TemplateArgumentVisitor.h`, and `Type.h`.
- Requires output support (`raw_ostream`) and AST printing policy/context.

Integration role:
- Central debugging/introspection facility used by AST dumps.
- The multiple-inheritance visitor setup means new AST node types can be pretty-printed by adding matching `VisitX` methods while reusing common traversal/formatting.

Risks:
- This header declares a very wide surface; keeping it synchronized with evolving AST node kinds is ongoing maintenance work.
- Many helpers depend on optional `ASTContext`/`SourceManager`; output quality degrades when absent.
- Since only declarations are present here, behavior depends on corresponding implementations elsewhere; consumers need both for full understanding.

Study notes:
- `ConstTemplateArgumentVisitor` and `ConstStmtVisitor` inheritance show how the generic visitor templates in adjacent headers are actually consumed.
- `VisitSYCLUniqueStableNameExpr` and many OpenACC/OpenMP entries indicate the dumper tracks modern extension nodes explicitly.
