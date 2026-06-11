# Research: sources/llvm-project/clang/unittests/Tooling/DependencyScannerTest.cpp

Source group: `group-006128-9abc8b90403a`
Grouped report: `Docs/researches/groups/group-006128-9abc8b90403a_research.md`

## `sources/llvm-project/clang/unittests/Tooling/DependencyScannerTest.cpp`
- Purpose: tests dependency scanning with emphasis on file-manager reuse, dependency ordering, `__has_include`, VFS-backed scans, and module-lookup filesystem behavior.
- Important symbols: `TestFileCollector`, `TestDependencyScanningAction`, `DependencyScanningService`, `DependencyScanningTool`, `CallbackActionController::lookupUnreachableModuleOutput`.
- Dependencies/integration: directly constructs tooling actions and compiler invocations, uses `InMemoryFileSystem` and a custom `InterceptorFS`, and captures dependency lists via `DependencyFileGenerator`.
- Coverage: repeated runs with hardlinks and shared `FileManager`, ordering preservation across scans, skipped-file behavior with `#pragma once`, VFS-only dependency file generation, and avoiding unnecessary file reads during failed module lookup.
- Risks/study notes: order assertions are significant here; these tests care not just about set membership but traversal/access sequence. The module-lookup test intentionally expects failure, using diagnostics only as a side effect while asserting filesystem access discipline.
