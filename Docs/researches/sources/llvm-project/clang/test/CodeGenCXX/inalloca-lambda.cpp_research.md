# Research: sources/llvm-project/clang/test/CodeGenCXX/inalloca-lambda.cpp

Source group: `group-005787-17c2a56c9baa`
Grouped report: `Docs/researches/groups/group-005787-17c2a56c9baa_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/inalloca-lambda.cpp`
- Purpose: tests MS ABI `inalloca` lowering for lambda call operators and conversion-to-function-pointer thunks.
- Important symbols/config: lambda `ld` taking `A` by value, static local `calls`, `decayToFp(ld)`, direct call `ld(A{})`; negative case with uncopyable-ish `B`.
- Dependencies/integration: i686 Windows MSVC ABI; checks generated `operator()`, `__invoke`, and `__impl` signatures and argument forwarding through `inalloca`.
- Risks/study notes: important for ABI thunk generation; the negative `B` case guards against accidental copy attempts for non-copyable parameters.
