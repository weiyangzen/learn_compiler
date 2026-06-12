# Research: sources/llvm-project/clang-tools-extra/clangd/refactor/tweaks/RemoveUsingNamespace.cpp

## Purpose

Implements a refactor that removes a top-level `using namespace` directive and qualifies affected references in the current file.

## Important APIs and Data Structures

`RemoveUsingNamespace`, `FindSameUsings`, `removeUsingDirective()`, `isTopLevelDecl()`, and `isDeclaredIn()` drive directive discovery, deletion, and reference qualification.

## Control Flow

`prepare()` accepts a selected top-level `UsingDirectiveDecl` whose nominated namespace has no nested using directives. `apply()` finds duplicate directives, determines references that resolve into the namespace and are visible after the first directive, removes all matching directives, and inserts `namespace::` at unqualified reference locations.

## Dependencies

Depends on clang AST declarations, `RecursiveASTVisitor`, clangd target finding, local top-level declarations, heuristic resolver, lexer token lookup, logging, and tooling replacements.

## Integration Points

Registered as a clangd refactor tweak and edits only the main file.

## Risks

Limitations include transitive using directives, operators, user-defined literals, macros, non-main-file references, and control-flow-sensitive directive removal around semicolons.

## Test and Build Signals

Signals are tweak tests for duplicate directives, namespace visibility, macro handling, operators/literals rejection, and edit conflict behavior.
