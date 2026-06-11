# Research: sources/llvm-project/clang/test/CodeGenCXX/fake-use-musttail.cpp

Source group: `group-005786-b89c537bfddc`
Grouped report: `Docs/researches/groups/group-005786-b89c537bfddc_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/fake-use-musttail.cpp`

- Purpose: verifies `llvm.fake.use` for extended variable liveness is emitted immediately before a `musttail` call and before alternate returns.
- Important symbols/config: `foo(int *e)` tail-calls `bar(e)` with `[[clang::musttail]]`.
- Dependencies/integration: tests interaction between debug/liveness preservation instrumentation and strict `musttail` IR placement rules.
- Risks/study notes: order matters here; inserting fake uses too early or after the tail call would violate either liveness intent or IR verifier constraints.
