# Research: sources/llvm-project/clang/include/clang/Edit/Rewriters.h

Source group: `group-004801-f2a51d5cbbeb`
Grouped report: `Docs/researches/groups/group-004801-f2a51d5cbbeb_research.md`

## `sources/llvm-project/clang/include/clang/Edit/Rewriters.h`
Purpose: declares specialized Objective-C source-to-source rewrite helpers.

Important symbols/configuration:
- `rewriteObjCRedundantCallWithLiteral`
- `rewriteToObjCLiteralSyntax`
- `rewriteToObjCSubscriptSyntax`

Dependencies:
- Tied to Objective-C AST nodes (`ObjCMessageExpr`, `ObjCMethodDecl`, `ObjCInterfaceDecl`, `ObjCProtocolDecl`), Cocoa knowledge via `NSAPI`, and edit application via `Commit`.
- `rewriteToObjCLiteralSyntax` optionally consults `ParentMap`.

Integration role:
- High-level refactoring entry points built on top of `Commit`.

Risks:
- This header exposes no contracts beyond `bool`; failure reasons and partial-edit behavior are hidden in implementation.
- Heavy specialization means callers need correct AST and Foundation semantic context.

Study notes:
- This is a declaration-only facade; the real behavior is elsewhere.
- Presence under `clang/Edit` shows `Commit` is intended for semantic refactorings, not only raw text patching.
