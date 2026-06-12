# Research: sources/llvm-project/clang-tools-extra/unittests/include/common/VirtualFileHelper.h

## Purpose
This header defines `clang::VirtualFileHelper`, a small test utility for creating a `SourceManager` with virtual files and caller-provided contents. It lets unit tests exercise source-manager behavior without real filesystem files.

## Important APIs/data structures
- `VirtualFileHelper::mapFile(FileName, Code)` records a virtual filename/content pair.
- `VirtualFileHelper::getNewSourceManager()` constructs a fresh `SourceManager`, maps all recorded files, and returns it by reference.
- `VirtualFileHelper::mapVirtualFiles(SourceManager &SM)` maps recorded files into an existing source manager.
- Private state includes `DiagnosticOptions`, `DiagnosticsEngine`, `TextDiagnosticPrinter`, `FileManager`, `SmallVector<VirtualFile, 1>`, and a `unique_ptr<SourceManager>`.

## Control flow
- Construction initializes diagnostics and a file manager.
- `mapFile` appends to the `VirtualFiles` vector.
- `getNewSourceManager` resets the owned source manager and delegates to `mapVirtualFiles`.
- `mapVirtualFiles` creates memory buffers, registers virtual file entries with size and zero modification time, and overrides file contents in the source manager.

## Dependencies
- Depends on clang basic diagnostics, file manager, source manager, frontend text diagnostic printer, LLVM memory buffers, and LLVM containers.
- Emits diagnostics to `llvm::outs()` through `TextDiagnosticPrinter`.

## Integration points
- Intended for clang unit tests that need source locations over synthetic files.
- Can either own a new `SourceManager` or populate one supplied by a test fixture.

## Risks
- The include guard name references `CLANG_MODERNIZE`, which is historical and could be confusing but still functional.
- Virtual file modification time is fixed at zero; tests relying on timestamps need another helper.
- Returned `SourceManager &` is owned by the helper, so lifetime is tied to the helper instance.

## Test/build signals
- Build signal: header compiles wherever clang unit tests include common test utilities.
- Runtime signal: tests using the helper can resolve virtual file entries and read the overridden buffer contents from `SourceManager`.
