# Research: sources/llvm-project/clang/lib/AST/CommentSema.cpp

Source group: `group-004826-9ba74e5a7bb1`
Grouped report: `Docs/researches/groups/group-004826-9ba74e5a7bb1_research.md`

## `sources/llvm-project/clang/lib/AST/CommentSema.cpp`

Purpose: performs semantic checks and final AST construction for parsed documentation comments, tying commands to the attached declaration and issuing diagnostics/fix-its.

Important symbols/configuration:
- `Sema::setDecl` initializes `DeclInfo` for the documented declaration.
- `actOn...` methods allocate AST nodes and attach parsed data.
- Validation routines include `checkFunctionDeclVerbatimLine`, `checkContainerDeclVerbatimLine`, `checkContainerDecl`, `checkBlockCommandEmptyParagraph`, `checkReturnsCommand`, `checkBlockCommandDuplicate`, `checkDeprecatedCommand`.
- Parameter/template-parameter handling is done through `actOnParamCommand...`, `actOnTParamCommand...`, and `resolveParamCommandIndexes`.
- HTML balancing is tracked with `HTMLOpenTags`; start/end-tag validation is incremental.

Dependencies:
- Depends on declaration/type metadata through `DeclInfo`, `Decl`, `DeclTemplate`, Objective-C decls, attributes, preprocessor macro lookup, and typo correction helpers.
- Uses command properties from `CommentCommandTraits` and diagnostics from `DiagnosticComment`.

Integration role:
- Final semantic layer of the comment pipeline: parser shapes syntax, this file validates meaning against the documented declaration.
- Generates user-facing diagnostics and fix-its, including deprecation-attribute insertion suggestions.

Risks:
- Many checks are declaration-kind-sensitive; missing `DeclInfo` coverage or new command flags can cause mismatches.
- Typo correction and duplicate detection intentionally depend on partial state such as orphaned params or previously-seen commands.
- HTML open-tag stack persists until `actOnFullComment`, so parser recovery affects later diagnostics.

Study notes:
- `DeclInfo::fill` in `Comment.cpp` is a prerequisite for understanding most `Sema` decisions here.
- The parameter-resolution logic is two-pass: exact resolution first, typo suggestions second.
- `checkDeprecatedCommand` is notable for source-level fix-it generation using `Preprocessor` spelling lookup.
