# Research: sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/RunLoopAutoreleaseLeakChecker.cpp

Source group: `group-004996-5b37fecc518f`
Grouped report: `Docs/researches/groups/group-004996-5b37fecc518f_research.md`

## `sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/RunLoopAutoreleaseLeakChecker.cpp`
- Purpose: AST-only checker for Objective-C/XPC patterns where temporary autoreleased objects are created before launching the main run loop and may live until process exit.
- Important symbols: matcher bindings like `RunLoopBind`, `RunLoopRunBind`, `OtherMsgBind`, `AutoreleasePoolBind`; `seenBefore()` approximates order within a statement tree; `checkTempObjectsInSamePool()` and `checkTempObjectsInNoPool()` build the two main matchers.
- Dependencies: uses AST matchers rather than path-sensitive execution, plus basic bug reporting through `EmitBasicReport`.
- Integration role: complementary to retain-count analysis; it catches structural autorelease-pool misuse patterns that do not need symbolic ownership tracking.
- Risks: `seenBefore()` is explicitly incomplete/unsound as an ordering approximation; matcher-based detection may miss semantically equivalent cases or flag unusual but safe code layouts.
- Study notes: distinction between “same autorelease pool” and “no pool / pool of last resort” is central to the emitted message wording.
