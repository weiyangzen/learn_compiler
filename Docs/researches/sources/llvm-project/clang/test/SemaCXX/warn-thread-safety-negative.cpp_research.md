# Research: sources/llvm-project/clang/test/SemaCXX/warn-thread-safety-negative.cpp

Source group: `group-006083-3f9b7c14f102`
Grouped report: `Docs/researches/groups/group-006083-3f9b7c14f102_research.md`

## `sources/llvm-project/clang/test/SemaCXX/warn-thread-safety-negative.cpp`
Purpose: focused `-verify` test for negative capabilities, i.e. requirements of the form `!mu`, with `-Wthread-safety-negative` enabled. It checks that Clang diagnoses both acquiring a lock when negative capability is required and calling functions that require a lock to be absent.

Important symbols/configuration:
- `RUN:` lines cover C++11 with `USE_CAPABILITY=0/1`, `-Wthread-safety`, `-Wthread-safety-beta`, and crucially `-Wthread-safety-negative`.
- Local fixtures are simpler than the main file: `Mutex`, `ReentrantMutex`, and `MutexLock`.
- `operator!()` on mutex types is the key enabler for negative capability expressions.
- Test namespaces:
  - `SimpleTest` checks basic `!mu` requirements, interaction with direct locking and scoped locking, and special treatment of `REENTRANT_CAPABILITY`.
  - `ScopeTest` checks name lookup/canonicalization for globals, namespace globals, and static members under negative requirements.
  - `DoubleAttribute` probes combined attributes on one declaration (`EXCLUSIVE_LOCKS_REQUIRED` plus `UNLOCK_FUNCTION`) in a template context.

Dependencies/integration role:
- Also depends on `thread-safety-annotations.h`.
- Complements the main analysis file by isolating diagnostics that are disabled there via `-Wno-thread-safety-negative`.
- Verifies negative-capability name resolution across scopes, which is important for Sema attribute binding and canonicalization.

Risks:
- Negative capability behavior is narrower and more experimental; comments like `// warning?` suggest some semantics were still under discussion.
- Diagnostic correctness depends on scope resolution (`globalMutex`, `::globalMutex`, `ns::globalMutex`, static members), making it sensitive to canonicalization bugs.
- Reentrant mutex handling is intentionally distinct; future policy changes could alter expectations.

Study notes:
- The essential rule under test is: `EXCLUSIVE_LOCKS_REQUIRED(!mu)` means the function may only be called when `mu` is not held.
- Compare `Mutex` versus `ReentrantMutex`: ordinary mutex acquisition under `!mu` warns, but reentrant acquisition is allowed.
- The file is best read as a supplement to the larger thread-safety test: it isolates negative-capability semantics without the noise of the full feature matrix.
