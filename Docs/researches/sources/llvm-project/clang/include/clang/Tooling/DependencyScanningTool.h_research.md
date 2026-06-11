# Research: sources/llvm-project/clang/include/clang/Tooling/DependencyScanningTool.h

Source group: `group-004817-7aa4db8eb0fb`
Grouped report: `Docs/researches/groups/group-004817-7aa4db8eb0fb_research.md`

## `sources/llvm-project/clang/include/clang/Tooling/DependencyScanningTool.h`
- High-level API for dependency scanning workers: makefile deps, P1689 module deps, explicit-build module graphs, and lower-level `computeDependencies`.
- `DependencyScanningTool` wraps a `DependencyScanningWorker`; `CompilerInstanceWithContext` is a stateful helper that normalizes command lines, diagnostics, output options, prebuilt-module attrs, and repeated by-name scans.
- Integration/risk: this is build-system-facing infrastructure. Command-line normalization, `AlreadySeen` module tracking, overlay VFS handling, and source-location offset scaling (`MaxNumOfQueries`) are key correctness points.
