# Research: sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/ObjCMissingSuperCallChecker.cpp

Source group: `group-004995-03164a6d1085`
Grouped report: `Docs/researches/groups/group-004995-03164a6d1085_research.md`

## `sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/ObjCMissingSuperCallChecker.cpp`
- Purpose: AST checker for missing mandatory `[super ...]` calls in selected Objective-C framework override methods.
- Important data: lazily initialized `SelectorsForClass` map populated from `SelectorDescriptor` arrays for `UIViewController`, `UIResponder`, `NSResponder`, and `NSDocument`.
- Key symbols: `FindSuperCallVisitor`, `isCheckableClass()`, `initializeSelectors()`, `checkASTDecl()`.
- Integration role: runs on `ObjCImplementationDecl`, walks instance methods, and emits a basic report if the method body never sends the same selector to `super`.
- Risks: only one-argument-or-zero selectors are supported; matching is superclass-name-based and hardcoded; no interprocedural reasoning for helper methods that invoke `super` indirectly.
- Study notes: the large trailing TODO block documents known framework gaps and exceptions like methods that should never call super.
