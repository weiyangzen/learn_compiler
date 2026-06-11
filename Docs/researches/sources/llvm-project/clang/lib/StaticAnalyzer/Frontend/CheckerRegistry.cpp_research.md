# Research: sources/llvm-project/clang/lib/StaticAnalyzer/Frontend/CheckerRegistry.cpp

Source group: `group-005006-8ec6955c74f9`
Grouped report: `Docs/researches/groups/group-005006-8ec6955c74f9_research.md`

## `sources/llvm-project/clang/lib/StaticAnalyzer/Frontend/CheckerRegistry.cpp`
Purpose: owns checker/package registration, plugin loading, dependency resolution, option registration/validation, and enabled-checker initialization order. Important symbols: `CheckerRegistry` constructor, `initializeRegistry`, `resolveDependencies`, `resolveCheckerAndPackageOptions`, `validateCheckerOptions`, `addChecker`, `addPackage`, and helper routines `collectStrongDependencies` / `collectWeakDependencies` / `insertAndValidate`. Dependencies/integration: consumes built-in checker tables from `Checkers.inc`, dynamically loads plugins via `llvm::sys::DynamicLibrary`, reports frontend/driver diagnostics, and populates `CheckerManager` registration state. Risks/study notes: plugin compatibility is exact-string-gated by `CLANG_ANALYZER_API_VERSION_STRING`; strong dependencies must resolve or a checker is skipped, while weak dependencies only activate when already enabled. Option validation silently restores defaults in compatibility mode, so diagnostics behavior depends on `ShouldEmitErrorsOnInvalidConfigValue`.
