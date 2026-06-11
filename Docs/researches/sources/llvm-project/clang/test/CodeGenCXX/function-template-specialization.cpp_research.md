# Research: sources/llvm-project/clang/test/CodeGenCXX/function-template-specialization.cpp

Source group: `group-005787-17c2a56c9baa`
Grouped report: `Docs/researches/groups/group-005787-17c2a56c9baa_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/function-template-specialization.cpp`
- Purpose: broad template instantiation/mangling test covering redeclarations, explicit specialization with local statics, and deferred lambda-dependent instantiation (`GH125747`).
- Important symbols/config: primary template `next`, tests in `test`/`test2`; namespace `PR21904::GetData<int>` with two local statics; namespace `GH125747` with generic lambda invoking `G`.
- Dependencies/integration: Itanium ABI, `-Wundefined-func-template -verify`; checks both emitted symbol references and local-static naming.
- Risks/study notes: mixes semantic instantiation timing with CodeGen naming; especially useful for studying local-static suffixing and late template definition use.
