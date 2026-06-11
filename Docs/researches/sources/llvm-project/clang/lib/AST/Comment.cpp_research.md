# Research: sources/llvm-project/clang/lib/AST/Comment.cpp

Source group: `group-004826-9ba74e5a7bb1`
Grouped report: `Docs/researches/groups/group-004826-9ba74e5a7bb1_research.md`

## `sources/llvm-project/clang/lib/AST/Comment.cpp`

Purpose: implements core comment-AST node behavior plus declaration classification logic used to attach semantic metadata from documented declarations to parsed comments.

Important symbols/configuration:
- Static assertions enforce that comment AST node classes and `DeclInfo` are trivially destructible because they are bump-allocated.
- `Comment::getCommentKindName`, `child_begin`, `child_end` provide dynamic dispatch over generated comment node kinds from `CommentNodes.inc`.
- `TextComment::isWhitespaceNoCache` and `ParagraphComment::isWhitespaceNoCache` normalize whitespace-only detection.
- `DeclInfo::fill` classifies the attached `Decl` into function/class/variable/template/etc and extracts parameters, return type, template parameters, and variadic-ness.
- `lookThroughTypedefOrTypeAliasLocs` and `getFunctionTypeLoc` recover function-like signatures even through aliases / wrappers such as single-argument template specializations.

Dependencies:
- Depends on `Decl`, `DeclObjC`, `DeclTemplate`, type-location APIs, and generated node tables in `CommentNodes.inc`.
- Uses `ASTContext`-side type/source information rather than raw tokens.

Integration role:
- Bridges parsed comments with declaration metadata used later by comment semantic analysis.
- Makes typedefs, type aliases, and some wrapper types look function-like for documentation commands such as `\param` / `\returns`.

Risks:
- `DeclInfo::fill` is a large `Decl::Kind` switch; adding new decl kinds without updating it can silently degrade documentation semantics.
- Function-wrapper detection for template specializations is intentionally heuristic and narrow.
- Whitespace detection in paragraphs only accepts `TextComment` children; mixed inline nodes make the paragraph non-whitespace.

Study notes:
- Generated node-kind dispatch is central; `CommentNodes.inc` drives both kind names and child iteration checks.
- `DeclInfo::fill` is the key entry point if researching why doc commands behave differently across declaration kinds.
