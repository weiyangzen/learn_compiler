# Research: sources/llvm-project/clang/test/SemaCXX/warn-thread-safety-parsing.cpp

Source group: `group-006084-f5455fd44930`
Grouped report: `Docs/researches/groups/group-006084-f5455fd44930_research.md`

## `sources/llvm-project/clang/test/SemaCXX/warn-thread-safety-parsing.cpp`
Purpose: exhaustive parser/semantic validation for Clang thread-safety attributes under `-Wthread-safety`, across default/C++98/C++11 modes. Important symbols are the attribute macros (`LOCKABLE`, `GUARDED_BY`, `EXCLUSIVE_LOCK_FUNCTION`, `UNLOCK_FUNCTION`, etc.), the fake capability types (`Mutex`, `MutexLock`, wrappers/pointers/references), and dense `expected-warning` / `expected-error` annotations covering placement rules, argument parsing, function-pointer support, templates, inheritance, nested classes, and regression cases. Dependencies are only Clang builtins like `__has_attribute`, attribute spellings, and the `-verify` test harness; integration role is to pin the Sema contract for how thread-safety annotations are parsed before later analysis runs. Risks/study notes: the file documents several known gaps (`FIXME` on function-definition parsing, template-instantiation warnings, some source-location bugs, static-member diagnostics differing by dialect), so it is both a spec and a backlog snapshot.
