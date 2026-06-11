# Research: sources/llvm-project/clang/test/CodeGenCXX/microsoft-abi-try-throw.cpp

Source group: `group-005790-547ca0dbd123`
Grouped report: `Docs/researches/groups/group-005790-547ca0dbd123_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/microsoft-abi-try-throw.cpp`
Purpose: focused EH smoke test for `try/catch` lowering and primitive `throw` metadata on Win32. Important symbols are the generated `TypeDescriptor`/`CatchableType`/`ThrowInfo` for `int`, the `catchpad` forms in `main` and `qual_catch`, and the `_CxxThrowException` call in the `THROW` configuration. Integration role: protects the end-to-end path from source `throw int(...)` and `catch(int)` / `catch(const int*)` into Windows funclet IR; risk is low but sensitive to EH IR shape changes, and study should compare `TRY` vs `THROW` modes to see metadata production separately from landing-pad lowering.
