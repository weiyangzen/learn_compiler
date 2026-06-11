# Research: sources/llvm-project/clang/test/CodeGenCXX/lambda-conversion-op-cc.cpp

Source group: `group-005787-17c2a56c9baa`
Grouped report: `Docs/researches/groups/group-005787-17c2a56c9baa_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/lambda-conversion-op-cc.cpp`
- Purpose: verifies lambda conversion-to-function-pointer respects calling conventions and emits matching `__invoke` thunks.
- Important symbols/config: macro `CC`, Linux default/vectorcall cases, Win32 thiscall/stdcall/fastcall/vectorcall conversions, unary `+lambda`.
- Dependencies/integration: Linux and MSVC targets; checks conversion operator names, returned function pointer, and thunk/operator call conventions.
- Risks/study notes: ABI-sensitive lambda lowering test; especially important for Windows multi-CC support.
