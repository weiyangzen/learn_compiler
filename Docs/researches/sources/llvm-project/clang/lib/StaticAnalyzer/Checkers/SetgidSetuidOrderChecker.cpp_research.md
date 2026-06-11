# Research: sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/SetgidSetuidOrderChecker.cpp

Source group: `group-004996-5b37fecc518f`
Grouped report: `Docs/researches/groups/group-004996-5b37fecc518f_research.md`

## `sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/SetgidSetuidOrderChecker.cpp`
- Purpose: detects suspicious privilege-drop ordering where `setuid(getuid())` is followed by `setgid(getgid())`, a sequence likely to fail.
- Important symbols: `LastSetPrivilegeCall` and `LastSetuidCallSVal` program-state traits; `processSetuid()`, `processSetgid()`, and `evalAssume()` which suppresses the warning on branches checking setuid failure.
- Dependencies: built on `CallDescription` matching for libc privilege APIs and symbolic branch reasoning for the setuid return value.
- Integration role: small state machine checker tracking recent privilege-revocation intent across calls.
- Risks: intentionally pattern-specific. It only recognizes direct `getuid()`/`getgid()` calls in argument 0 and resets state on other privilege-changing APIs, so wrappers or reordered expressions are out of scope.
- Study notes: note-tagging the `setuid` call and later marking its return symbol interesting is the mechanism that ties the final report back to the earlier call site.
