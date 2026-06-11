# Research: sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/NoReturnFunctionChecker.cpp

Source group: `group-004994-1ef8691d7040`
Grouped report: `Docs/researches/groups/group-004994-1ef8691d7040_research.md`

## `sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/NoReturnFunctionChecker.cpp`
- Purpose: stops path exploration after calls/messages known not to return.
- Important symbols: `checkPostCall()` recognizes `AnalyzerNoReturnAttr`, language `noreturn`, callee function type ext-info, and a hardcoded list of well-known terminating C functions; `checkPostObjCMessage()` handles `AnalyzerNoReturnAttr` and two `NSAssertionHandler` selectors.
- Dependencies/integration: post-call/post-message checker that emits sink nodes rather than bug reports; uses selector helpers and function type metadata.
- Risks/study notes: coverage partly depends on hardcoded names and special cases. The ObjC path explicitly avoids broader dynamic-dispatch assumptions, so only well-known handlers are modeled.
