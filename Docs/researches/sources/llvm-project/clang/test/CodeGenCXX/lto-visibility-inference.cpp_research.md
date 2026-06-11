# Research: sources/llvm-project/clang/test/CodeGenCXX/lto-visibility-inference.cpp

Source group: `group-005787-17c2a56c9baa`
Grouped report: `Docs/researches/groups/group-005787-17c2a56c9baa_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/lto-visibility-inference.cpp`
- Purpose: tests which class types receive whole-program-vtable `type.test` checks under LTO visibility inference on Itanium and MS ABIs.
- Important symbols/config: classes `C1`..`C11` with default visibility, dllexport/dllimport, `lto_visibility_public`, `uuid`, `std`/`stdext` namespaces, anonymous namespace; function `f(...)` dispatches virtual calls.
- Dependencies/integration: `-flto -fwhole-program-vtables`, hidden visibility on Itanium, optional `-flto-visibility-public-std` on MSVC; checks presence/absence of `type.test`.
- Risks/study notes: optimization/security policy test for WPD eligibility; standard-library visibility flag materially changes coverage on MS ABI.
