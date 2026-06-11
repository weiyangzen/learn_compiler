# Research: sources/llvm-project/clang/test/SemaCXX/exception-spec-no-exceptions.cpp

Source group: `group-006072-c8e5acb67a61`
Grouped report: `Docs/researches/groups/group-006072-c8e5acb67a61_research.md`

## `sources/llvm-project/clang/test/SemaCXX/exception-spec-no-exceptions.cpp`
- Purpose: confirms exception-spec checking is suppressed when C++ exceptions are not enabled, even if `-fexceptions` / ObjC exceptions are on.
- Important configuration: explicitly excludes `-fcxx-exceptions`; uses `%std_cxx98-14`, `-fexceptions`, `-fobjc-exceptions`, `expected-no-diagnostics`.
- Important symbols: redeclaration case `test0::foo`, override case `test1::{A,B}`, call-site permissiveness case `test2`.
- Dependencies/integration: tests semantic gating: exception specifications should not be meaningfully enforced as C++ exception rules without `-fcxx-exceptions`.
- Risks/study notes: important mode-combination test; easy to regress when shared exception-spec code forgets to consult language options.
