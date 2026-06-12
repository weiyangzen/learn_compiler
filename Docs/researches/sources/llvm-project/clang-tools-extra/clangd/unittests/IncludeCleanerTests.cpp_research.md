# Research: sources/llvm-project/clang-tools-extra/clangd/unittests/IncludeCleanerTests.cpp

## Purpose

`IncludeCleanerTests.cpp` validates clangd include-cleaner behavior: detecting unused direct includes, identifying missing direct includes for used symbols, and producing diagnostics with insertion fixes. It covers normal headers, system and angled headers, IWYU pragmas, private-to-public header mappings, macros, Objective-C suppression, resource-dir filtering, duplicate findings, batch fixes, and same-spelling headers from different paths.

The file is a focused regression suite for `computeIncludeCleanerFindings()` and `issueIncludeCleanerDiagnostics()` as used by clangd diagnostics.

## Important APIs and Data Structures

- `IncludeCleanerFindings` carries `UnusedIncludes` and `MissingIncludes`.
- `computeIncludeCleanerFindings(AST)` computes include-cleaner findings from a `ParsedAST`; an overload accepts a flag enabling unused angled-header reporting.
- `issueIncludeCleanerDiagnostics(AST, Code, Findings, FS, IgnoreHeaders, AngledHeaders, QuotedHeaders)` turns findings into clangd `Diag` objects and fix-its.
- `MissingIncludeDiagInfo` records a used `include_cleaner::Symbol`, reference range, and candidate provider headers.
- `Diag`, `Fix`, and text edits are matched with local GoogleMock matchers.
- `include_cleaner::Header` and `include_cleaner::Symbol` represent provider headers and referenced symbols from clang-include-cleaner.
- `TestTU`, `ParsedAST`, `Annotations`, `MockFS`, `positionToOffset()`, and `halfOpenToRange()` provide source construction, AST access, and range conversion.

Local helpers include `guard()` for `#pragma once` headers, `writtenInclusion()` for matching include spelling, `Diag()` and `Fix()` matchers, `FixMessage()`, and `withFix()` for matching diagnostic fix lists.

## Control Flow

The tests build synthetic translation units with `TestTU`, populate `AdditionalFiles` for headers, set include paths through `ExtraArgs`, and then call `computeIncludeCleanerFindings()`. Assertions check either raw findings or diagnostics derived from them.

Unused-include tests compare `Findings.UnusedIncludes` against expected direct includes. They distinguish quoted headers, unguarded headers, system headers, non-system angled headers, standard-library-like includes, and optional reporting of angled headers.

Missing-include tests build code where symbols are reachable only through transitive includes. They verify that findings point to the source range of the used symbol and that diagnostics insert the preferred direct include at the right annotated insertion point. The main diagnostic test also verifies quoted-versus-angled policies, ignored headers, macro references, private-header pragmas, stdlib mapping, and the aggregate "add all missing includes" fix.

Later tests cover IWYU pragmas, export behavior, Objective-C early suppression, umbrella/private include behavior, macro expansions through included files, uniqueness of missing includes, crash regressions, preferred provider selection, batch fix construction, verbatim equivalence, resource-dir includes, and identical written include names resolving to different files.

## Dependencies

The file depends on clangd `Annotations.h`, `Diagnostics.h`, `IncludeCleaner.h`, `ParsedAST.h`, `SourceCode.h`, `TestFS.h`, and `TestTU.h`. It also depends on `clang-include-cleaner/Analysis.h` and `clang-include-cleaner/Types.h`, Clang AST/source-manager/token APIs, LLVM containers and error utilities, and GoogleTest/GoogleMock.

All source fixtures are synthetic strings and virtual files created through `TestTU`; the tests do not require scanning the full repository.

## Integration Points

The tests exercise the boundary between clangd diagnostics and clang-include-cleaner analysis. They integrate with:

- `ParsedAST` construction and token/source-manager ranges.
- Header search configuration via `-I`, `-isystem`, language mode flags, and resource directory behavior.
- clangd diagnostic/fix-it structures and insertion-point logic.
- IWYU pragmas such as `keep`, `export`, and `private, include`.
- stdlib/header spelling policies for angled and quoted insertions.
- macro-reference accounting for both missing includes and ignored ambiguous references.

Changes in include-cleaner symbol/provider analysis, clangd diagnostic wording, header insertion ordering, or header spelling policy can all surface here.

## Risks

- Diagnostic matching is exact for messages, ranges, replacement text, and fix messages, so wording or insertion-order changes can break tests even when behavior remains acceptable.
- Header search behavior is sensitive to `ExtraArgs`, synthetic path construction, and system-versus-user include classification.
- Macro-origin ranges are subtle; the file documents at least one FIXME around macro expansion reference location.
- IWYU pragma interpretation can affect both unused and missing include expectations.
- Resource-dir and standard-library filtering are environment-sensitive areas, though the tests try to model them with virtual files.
- Same-spelling or transitive-provider cases risk accidental deduplication that loses file identity.

## Test and Build Signals

The relevant GoogleTest suite is `IncludeCleaner.*`. High-signal tests include `IncludeCleaner.GetUnusedHeaders`, `IncludeCleaner.GenerateMissingHeaderDiags`, `IncludeCleaner.IWYUPragmas`, `IncludeCleaner.MacroExpandedThroughIncludes`, `IncludeCleaner.BatchFix`, `IncludeCleaner.ResourceDirIsIgnored`, and `IncludeCleaner.DifferentHeaderSameSpelling`.

Build errors usually indicate API drift in include-cleaner findings, diagnostics, source range helpers, or test utility types. Runtime failures point to changed unused-include analysis, missing-provider selection, diagnostic text/fix generation, or include spelling/insertion policy.
