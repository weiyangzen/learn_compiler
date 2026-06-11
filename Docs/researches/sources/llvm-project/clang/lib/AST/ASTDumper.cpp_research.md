# Research: sources/llvm-project/clang/lib/AST/ASTDumper.cpp

Source group: `group-004820-5e0b094aeabb`
Grouped report: `Docs/researches/groups/group-004820-5e0b094aeabb_research.md`

## `sources/llvm-project/clang/lib/AST/ASTDumper.cpp`
Purpose: implementation of AST dump entry points for many AST node categories, plus helper logic for template declarations, invalid `DeclContext`s, and lookup-table dumping. This is debugging/introspection infrastructure rather than end-user diagnostic formatting.

Important symbols/configuration:
- `ASTDumper::dumpInvalidDeclContext(const DeclContext *)`: prints a guarded representation for corrupt/invalid `DeclContext`s instead of asserting on a bad cast.
- `ASTDumper::dumpLookups(const DeclContext *, bool DumpDecls)`: dumps `StoredDeclsMap` contents, primary-context relationships, hidden declarations, and optionally walks redeclaration chains earliest-first.
- `dumpTemplateDeclSpecialization(...)` and `dumpTemplateDecl(...)`: shared helpers for `FunctionTemplateDecl`, `ClassTemplateDecl`, and `VarTemplateDecl`; they decide when to visit full specializations vs only dumping references and whether explicit instantiations are included.
- Public dump entry points are added for many AST-facing types: `QualType`, `Type`, `TypeLoc`, `Decl`, `DeclContext`, `Stmt`, `Comment`, `APValue`, `ConceptReference`, `TemplateName`, `TemplateArgument`.
- `Decl::dump(raw_ostream &, bool Deserialize, ASTDumpOutputFormat Format)`: key dispatcher choosing text dump via `ASTDumper` or JSON dump via `JSONDumper`.

Dependencies:
- `ASTDumper` interface plus AST subsystems such as concepts, lookup tables, source management, comments, and JSON dumping.
- `SourceManager`, printing policy, diagnostics color settings, and comment command traits are pulled from `ASTContext`.
- Uses LLVM `raw_ostream` and `LLVM_DUMP_METHOD` hooks for debugger-friendly APIs.

Integration role:
- Provides the concrete implementation behind ubiquitous `.dump()` debugging methods on AST entities.
- Serves both textual and JSON AST dump consumers.
- Supports debugging serialized/external lookup state through `Deserialize` and `hasExternalVisibleStorage()` paths.

Risks:
- Dump behavior is traversal-mode-sensitive: `dumpTemplateDecl` only visits specializations when `GetTraversalKind() == TK_AsIs`.
- Template specialization dumping includes a FIXME about `redecls()` sometimes yielding less-specific types; this implies brittle type assumptions around redeclaration chains.
- `DeclContext::dumpAsDecl` and `dumpInvalidDeclContext` are defensive against invalid AST state, so callers may encounter partial output instead of strong guarantees.
- `Decl::dump(..., ADOF_JSON)` ignores `Deserialize` with a FIXME, so JSON and text dump modes are not behaviorally identical.

Study notes:
- This file is mostly plumbing and entry points; the actual node-by-node formatting lives in `ASTDumper`/`JSONDumper` implementations elsewhere.
- The most substantive local logic is in lookup dumping and template specialization traversal rules.
- For debugger usage, note the consistent pattern: construct dumper with `Context.getDiagnostics().getShowColors()` when context exists, otherwise disable colors.
