# Research: sources/llvm-project/clang/utils/TableGen/TableGenBackends.h

Source group: `group-006136-80b24c39da24`
Grouped report: `Docs/researches/groups/group-006136-80b24c39da24_research.md`

## `sources/llvm-project/clang/utils/TableGen/TableGenBackends.h`
Purpose: central declaration header for all Clang TableGen backend entrypoints.

Important symbols/configuration:
- Declares every `Emit*` function consumed by `TableGen.cpp`, including `EmitSveHeader`, `EmitSveBuiltinsJSON`, `EmitSmeBuiltinZAState`, etc.
- Uses forward declarations for `llvm::raw_ostream` and `llvm::RecordKeeper` to avoid heavy includes.

Dependencies/integration:
- Sits between backend implementations and the top-level driver.
- ABI-wise this is just C++ source-level coupling, but it is the compile-time contract for all generators.

Risks:
- Signature drift between declarations and implementations will break builds immediately.
- The file is long and manually maintained; omissions are easy when adding a backend.

Study notes:
- When tracing a generator, start from its declaration here, then find the implementation and its `TableGen.cpp` dispatcher case.
