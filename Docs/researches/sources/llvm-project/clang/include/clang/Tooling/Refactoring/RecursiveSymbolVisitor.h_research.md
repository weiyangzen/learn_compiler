# Research: sources/llvm-project/clang/include/clang/Tooling/Refactoring/RecursiveSymbolVisitor.h

Source group: `group-004817-7aa4db8eb0fb`
Grouped report: `Docs/researches/groups/group-004817-7aa4db8eb0fb_research.md`

## `sources/llvm-project/clang/include/clang/Tooling/Refactoring/RecursiveSymbolVisitor.h`
- CRTP wrapper around `RecursiveASTVisitor` that reports occurrences of named symbols across declarations, expressions, type locations, qualifiers, and designated initializers.
- Override point is `visitSymbolOccurrence(const NamedDecl*, ArrayRef<SourceRange>)`; built-in traversal covers constructors, decl refs, member refs, offsetof fields, template parms/specs, typedefs, namespace qualifiers, and field designators.
- Study note: source ranges are token-based via `Lexer::getLocForEndOfToken`, so macro/lexing behavior is central to accurate rename-like tooling.
