# Research: sources/llvm-project/clang/test/CodeGenCXX/inalloca-stmtexpr.cpp

Source group: `group-005787-17c2a56c9baa`
Grouped report: `Docs/researches/groups/group-005787-17c2a56c9baa_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/inalloca-stmtexpr.cpp`
- Purpose: regression for statement-expression control flow escaping an `inalloca` call before the call executes.
- Important symbols/config: `Foo`, `inalloca(Foo,Foo)`, `pr25102()` with `goto out` inside statement expression, `seqAbort()` with conditional `goto`.
- Dependencies/integration: i686 Windows MSVC ABI; checks unreachable inalloca call is cleaned away safely and documents remaining stack-leak FIXME on non-call path.
- Risks/study notes: lifecycle/RAUW bug guard; useful for understanding how deferred `inalloca` setup interacts with abnormal control flow.
