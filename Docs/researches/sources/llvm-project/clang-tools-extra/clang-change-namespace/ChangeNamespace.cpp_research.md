# Research: sources/llvm-project/clang-tools-extra/clang-change-namespace/ChangeNamespace.cpp

## Purpose

`ChangeNamespace.cpp` implements the AST-matcher callback that rewrites code from one namespace to another. It moves namespace bodies, preserves class forward declarations in the old namespace, and qualifies references whose lookup context changes after the move.

## Important APIs/data structures

- `ChangeNamespaceTool::registerMatchers()` installs matchers for old namespace blocks, forward declarations, `TypeLoc`s, nested-name specifiers, using declarations, calls, variables, and enum constants.
- `ChangeNamespaceTool::run()` dispatches each bound matcher result to movement or reference-fix routines.
- `moveOldNamespace()` records `MoveNamespace` ranges rather than moving text immediately.
- `moveClassForwardDeclaration()` deletes forward declarations from moved code and stores `InsertForwardDeclaration` entries for reinsertion.
- `replaceQualifiedSymbolInDeclContext()`, `fixTypeLoc()`, `fixUsingShadowDecl()`, and `fixDeclRefExpr()` produce symbol-qualification replacements.
- Helper routines cover namespace splitting/joining, shortest qualified names, conflict detection, source lexing, replacement merging, and namespace wrapping.

## Control flow

Construction normalizes old/new namespaces, computes the differing suffixes, compiles the file regex, and records allowed-symbol regexes. Match registration then defines which declarations and references are relevant inside files matching `FilePattern`.

During AST traversal, `run()` accumulates using declarations, records namespace movement metadata, removes forward declarations from the moved block, and creates localized replacements for type/function/variable/enum references. At translation-unit end, the tool applies all earlier replacements to an in-memory copy, cuts each old namespace body, wraps it in `DiffNewNamespace`, inserts it at the computed location, restores forward declarations, runs cleanup around replacements, and drops edits for nonmatching files.

## Dependencies

The file depends on Clang AST matchers, AST context and declaration APIs, `clang::Lexer`, `clang::format`, `clang::tooling::Replacement/Replacements`, `llvm::Regex`, LLVM casting, and source-manager file/offset APIs.

## Integration points

It is the implementation behind `ChangeNamespaceTool` declared in `ChangeNamespace.h` and used by the standalone `clang-change-namespace` driver. Its output is a `std::map<std::string, tooling::Replacements>` owned by `RefactoringTool`, later formatted and applied by the tool frontend.

## Risks

The implementation is sensitive to source ranges, macro expansions, replacement offset shifts, and namespace lookup ambiguity. It intentionally skips or special-cases template parameters, base constructor initializers, defaulted functions, class using-shadow declarations, overloaded operators, static out-of-line methods, anonymous namespaces, and allowed-symbol regexes. Incorrect matcher scope or conflict detection can either over-qualify code or leave references broken after moving namespaces.

## Test/build signals

Build signals are successful compilation of `clangChangeNamespace` and the `clang-change-namespace` tool. Functional signals are tests that move nested namespaces, preserve forward declarations, qualify external types/functions/variables/unscoped enum constants, honor using declarations and aliases, ignore allowed symbols, handle overlapping old/new namespaces, and keep output format-clean after `cleanupAroundReplacements`.
