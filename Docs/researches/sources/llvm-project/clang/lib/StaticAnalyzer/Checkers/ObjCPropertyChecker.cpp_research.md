# Research: sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/ObjCPropertyChecker.cpp

Source group: `group-004995-03164a6d1085`
Grouped report: `Docs/researches/groups/group-004995-03164a6d1085_research.md`

## `sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/ObjCPropertyChecker.cpp`
- Purpose: AST checker for synthesized `copy` properties whose declared type is a mutable Foundation collection class.
- Important symbols: `checkCopyMutable()` and `checkASTDecl(const ObjCPropertyDecl *)`.
- Integration role: simple declaration-level validation; checks only writable `copy` properties of ObjC object pointer type whose canonical pointee name starts with `NSMutable`.
- Risks: string-prefix type check is coarse; only warns when setter is synthesized, so custom setters are assumed intentional.
- Study notes: the warning is about semantic mismatch: `copy` of mutable collections usually yields an immutable instance inconsistent with the property type.
