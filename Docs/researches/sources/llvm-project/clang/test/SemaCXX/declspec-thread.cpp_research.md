# Research: sources/llvm-project/clang/test/SemaCXX/declspec-thread.cpp

Source group: `group-006070-e3f876172867`
Grouped report: `Docs/researches/groups/group-006070-e3f876172867_research.md`

## `sources/llvm-project/clang/test/SemaCXX/declspec-thread.cpp`
- Purpose: tests MS `__declspec(thread)` semantics, conflicts with `__thread`, initialization restrictions, and declaration matching.
- Important symbols: globals `a`–`i`, ctor/dtor-bearing TLS objects, local-scope rejection, forward declarations with TLS mismatch.
- Dependencies/configuration: i686 Win32, MS extensions, expectations split by `_MSC_VER >= 1900`.
- Integration role: thread-local storage semantic checks and MSVC-version compatibility behavior.
- Risks/study notes: ABI/tooling relevance is high because TLS initialization legality depends on target/MSVC mode; mismatch diagnostics protect ODR/storage consistency.
