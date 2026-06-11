# Research: sources/llvm-project/clang/unittests/Frontend/ASTUnitTest.cpp

Source group: `group-006123-89be4b0babd1`
Grouped report: `Docs/researches/groups/group-006123-89be4b0babd1_research.md`

## `sources/llvm-project/clang/unittests/Frontend/ASTUnitTest.cpp`
Purpose: tests persistence, file-buffer behavior, module-header handling, and command-line ASTUnit creation error/working-directory behavior in the frontend layer.

Important symbols/configuration:
- `ASTUnitTest::createASTUnit(bool isVolatile)` builds a temporary empty C++ source file, creates diagnostics and invocation objects, then calls `ASTUnit::LoadFromCompilerInvocation(...)`.
- Shared fixture state: temporary file descriptor/path, `ToolOutputFile`, `DiagnosticOptions`, `DiagnosticsEngine`, `CompilerInvocation`, `PCHContainerOperations`.
- Tests cover:
  - save/load preservation of printing-policy language options,
  - `getBufferForFile()` behavior when AST is volatile,
  - textual module headers in an in-memory VFS,
  - `CreateASTUnitFromCommandLine()` early-error path,
  - `-working-directory` propagation into both `FileSystemOptions` and VFS cwd.

Dependencies:
- Frontend/driver APIs: `CreateASTUnitFromArgs.h`, `CreateInvocationFromArgs.h`, `ASTUnit.h`, `CompilerInstance.h`, `CompilerInvocation.h`.
- Filesystem/VFS support: `FileManager`, `ToolOutputFile`, `VirtualFileSystem`, `FileSystem`, `Path`.
- `HeaderSearch` for textual-header probe.
- `gtest`.

Integration role:
- Exercises ASTUnit as a persisted and reloadable compilation artifact, not just an in-memory parse result.
- Connects driver-style argument parsing with frontend AST loading, which matters for tools like indexing, refactoring, and IDE services.
- Uses both real FS and in-memory FS paths, covering two common integration modes.

Risks:
- Temporary-file lifecycle is stateful in the fixture; failures before cleanup/commit can leave temp files behind.
- `createASTUnit()` writes an empty source and uses minimal args, so coverage is narrow for language-mode interactions.
- The `ModuleTextualHeader` test mainly guards against crashes, not semantic correctness beyond `getExistingFileInfo`.

Study notes:
- `SaveLoadPreservesLangOptionsInPrintingPolicy` is the strongest regression test here: it checks that serialized ASTUnit reload reconstructs language-sensitive printing policy correctly.
- The `isVolatile` flag materially changes file-buffer access expectations; that is the point of `GetBufferForFileMemoryMapping`.
- `LoadFromCommandLineEarlyError` demonstrates the `ErrUnit` out-parameter contract for partial failure reporting.
