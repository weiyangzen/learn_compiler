# Research: sources/llvm-project/clang-tools-extra/clangd/unittests/ConfigCompileTests.cpp

## Purpose

This file tests compilation of parsed clangd configuration fragments into executable `Config` mutations. It validates conditions, compile flags, CDB search policy, indexing, diagnostics, clang-tidy, external index settings, completion options, and style filters.

## Important APIs and Data Structures

- `ConfigCompileTests` holds `CapturedDiags`, `Config`, `Fragment`, and `Params`.
- `Fragment::compile()` produces a compiled fragment callable that applies settings to `Config` if conditions match.
- `Config` substructures under test include `CompileFlags`, `CDBSearch`, `Index`, `Diagnostics`, `Completion`, and `Style`.
- `Located<T>` values carry source locations for config entries and are compiled into values or regex predicates.

## Control Flow

Each test populates `Frag`, optionally sets `Parm.Path` or `Frag.Source`, calls `compileAndApply()`, then inspects resulting `Conf` and diagnostics. Condition tests cover path match/exclude and invalid regexes. Later tests cover flag edits, relative path handling, clang-tidy validation, trusted external indexes, mount-point path matching, background-index disabling, completion `AllScopes`, and header style filters.

## Dependencies

The file depends on `Config.h`, `ConfigFragment.h`, `ConfigTesting.h`, `Diagnostics.h`, `Feature.h`, `TestFS.h`, Clang diagnostic IDs, LLVM path/source-manager support, and gtest/gmock. Some assertions depend on build flags such as `CLANGD_TIDY_CHECKS`, `CLANGD_ENABLE_REMOTE`, and `CLANGD_PATH_CASE_INSENSITIVE`.

## Integration Points

Compiled config feeds clangd command mangling, diagnostics policy, include cleaner behavior, clang-tidy checks, index selection, completion behavior, and include style rendering. These tests connect the YAML fragment schema to runtime configuration effects.

## Risks

Path handling is platform-sensitive and depends on source directory context. Invalid regexes and unknown conditions must report diagnostics without applying unsafe assumptions. External indexes require trust checks and exact source selection. clang-tidy availability depends on build configuration, so expected diagnostics differ by feature flag. Header filters are regex-like predicates and can overmatch if compiled incorrectly.

## Test and Build Signals

Passing tests indicate parsed config fragments produce correct runtime behavior and diagnostics. Failures signal miscompiled config, broken path-relative matching, unsafe external index acceptance, wrong clang-tidy check filtering, or completion/style policy regressions.
