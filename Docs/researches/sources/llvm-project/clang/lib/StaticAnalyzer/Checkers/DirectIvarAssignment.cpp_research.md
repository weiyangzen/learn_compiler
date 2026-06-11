# Research: sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/DirectIvarAssignment.cpp

Source group: `group-004991-f297eea81c58`
Grouped report: `Docs/researches/groups/group-004991-f297eea81c58_research.md`

## `sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/DirectIvarAssignment.cpp`
- Purpose: Objective-C checker that warns when code writes directly to an ivar backing a property instead of using the setter.
- Important symbols: `DefaultMethodFilter` exempts init/dealloc/copy families and selector names containing `init`/`Init`; `DirectIvarAssignment::MethodCrawler` scans method bodies for assignment operators targeting `ObjCIvarRefExpr`; `AttrFilter` optionally narrows checking to annotated methods.
- Dependencies: ObjC AST (`ObjCImplementationDecl`, `ObjCPropertyDecl`, `ObjCIvarDecl`, method families, synthesized accessors), `AnnotateAttr`, `StmtVisitor`, `BugReporter`.
- Integration role: builds an ivar-to-property map per implementation via `findPropertyBackingIvar()`, then inspects each instance method body except synthesized accessors and filtered methods.
- Risks: only direct assignment operators are checked; other mutating patterns are invisible. Backing ivar discovery uses synthesized/default ivar naming heuristics. False-positive suppression relies on string-valued annotations.
- Study notes: checker option `AnnotatedFunctions` swaps the filter to only analyze methods annotated with `objc_no_direct_instance_variable_assignment`; assignments inside getter/setter implementations for the same property are exempted.
