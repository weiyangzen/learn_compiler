# Research: sources/llvm-project/clang/lib/Frontend/PrecompiledPreamble.cpp

Source group: `group-004918-24852780c5bf`
Grouped report: `Docs/researches/groups/group-004918-24852780c5bf_research.md`

## `sources/llvm-project/clang/lib/Frontend/PrecompiledPreamble.cpp`
Purpose: build, store, validate, and reattach a precompiled preamble (PCH for the prefix of the main file) to speed reparses.

Important symbols: `getInMemoryPreamblePath()` defines the synthetic path used for in-memory PCHs; `createVFSOverlayForPreamblePCH()` overlays the generated PCH into an in-memory VFS; `PreambleDependencyCollector` collects all dependencies including system ones; `MissingFileCollector` records candidate nonexistent include targets that would invalidate reuse if later created; `TemporaryFiles` and `TempPCHFile` manage temp PCH lifecycle; `PrecompilePreambleAction` and `PrecompilePreambleConsumer` wrap `GeneratePCH` / `PCHGenerator` to emit the preamble and invoke `PreambleCallbacks`; `PrecompiledPreamble::PCHStorage` abstracts temp-file vs in-memory storage.

Dependencies: touches `CompilerInvocation`, `CompilerInstance`, `FrontendOptions`, `PreprocessorOptions`, `HeaderSearch`, `PPCallbacks`, `ASTWriter`, VFS layers, crash recovery, and `PCHContainerOperations`. It also depends on main-file remapping via `PreprocessorOpts.addRemappedFile`.

Integration role: `PrecompiledPreamble::Build()` clones the invocation, constrains it to `frontend::GeneratePCH`, remaps the main file to the preamble slice, executes a special AST action, then records the preamble bytes plus hashes/mtimes of files used by the preamble. `CanReuse()` compares prefix bytes, recorded file hashes, remapped files/buffers, and previously missing files to decide cache validity. `AddImplicitPreamble()` / `OverridePreamble()` update `CompilerInvocation` and VFS so later compilation implicitly includes the stored PCH.

Risks: reuse correctness depends on file timestamp/size for normal files and MD5 for memory buffers; missing-file tracking is intentionally incomplete for pruned search roots; temp-file cleanup relies on destructor/static cleanup paths and has crash-recovery caveats; storage/VFS logic has subtle branches for real FS vs overlay FS, making it easy to break PCH accessibility.

Study notes: this file is central for clangd-like reparsing performance. The most important control points are `Build()`, `CanReuse()`, `configurePreamble()`, and `setupPreambleStorage()`. The callback hooks provide an extension surface without exposing the raw PCH generation mechanics.
