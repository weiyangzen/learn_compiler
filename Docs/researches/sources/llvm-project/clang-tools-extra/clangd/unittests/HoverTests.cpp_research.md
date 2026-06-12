# Research: sources/llvm-project/clang-tools-extra/clangd/unittests/HoverTests.cpp

## Purpose

`HoverTests.cpp` is the main clangd unit-test coverage for hover behavior. It verifies both semantic extraction through `getHover()` and formatting through `HoverInfo::present()`. The file exercises hover results for declarations, expressions, literals, macros, include directives, operators, fields, templates, Objective-C++ constructs, documentation, parameter documentation, provider headers, used symbols, value evaluation, and crash-prone invalid-code cases.

The tests are intentionally broad because hover sits at an integration point between parsed ASTs, clang semantic queries, clangd configuration, formatting, index lookup, include-provider analysis, documentation parsing, and LSP markup rendering.

## Important APIs and Data Structures

- `HoverInfo` is the central data structure under test. Important fields covered include `NamespaceScope`, `LocalScope`, `Name`, `Kind`, `Documentation`, `Definition`, `DefinitionLanguage`, `Type`, `ReturnType`, `Parameters`, `TemplateParameters`, `SymRange`, `Value`, `Size`, `Offset`, `Padding`, `Align`, `AccessSpecifier`, `CalleeArgInfo`, `CallPassType`, `Provider`, and `UsedSymbolNames`.
- `HoverInfo::PrintedType` is used to compare spelled and canonical types, especially when `Config::Hover.ShowAKA` is enabled or disabled.
- `HoverInfo::PassType` and `HoverInfo::PassType::PassMode` model whether a hovered call argument is passed by value, reference, or const reference, and whether conversion occurs.
- `getHover(ParsedAST &, Position, format::FormatStyle, const SymbolIndex *)` is the main production API exercised by most tests.
- `HoverInfo::present(MarkupKind)` is tested directly for plaintext and markdown output, including Doxygen-aware documentation rendering.
- `TestTU`, `Annotations`, `Config`, `WithContextValue`, `MemIndex`, `SymbolSlab`, and helpers such as `func()` provide the test harness, source annotations, configuration injection, and small in-memory indexes.
- The local `guard()` helper wraps header snippets in `#pragma once` for synthetic include files.

## Control Flow

Most semantic tests are table-driven. Each case supplies annotated source and a lambda that mutates an expected `HoverInfo`. The loop builds a `TestTU`, optionally adds language flags, target triples, or configuration, calls `getHover()`, and compares selected `HoverInfo` fields against expected values.

`Hover.Structured` focuses on declaration hovers and compares many structural fields, including memory-layout data. It fixes the target triple to `x86_64-pc-linux-gnu` to keep type sizes stable across platforms.

`Hover.All` broadens coverage to expressions, literals, variables, classes, templates, macros, operators, Objective-C++ constructs, and documentation fetched from a small `MemIndex`.

`Hover.Present`, `Hover.PresentDocumentation`, `Hover.ParseDocumentation`, `Hover.PresentHeadings`, and `Hover.PresentRulers` bypass AST construction and directly validate `HoverInfo::present()` output under markdown/plaintext and Doxygen/markdown comment policies.

Provider and include-directive tests build synthetic headers in `TestTU::AdditionalFiles`, then verify hover reports provider headers and used symbols for direct and transitive includes. Macro evaluation tests prepend a set of predefined macros and validate computed values/types or expected absence of evaluation.

Crash and negative tests deliberately build invalid or edge-case code and assert either no hover or a minimal hover, ensuring the hover path is tolerant of incomplete ASTs.

## Dependencies

The file depends on clangd headers `AST.h`, `Annotations.h`, `Config.h`, `Hover.h`, `Protocol.h`, `TestFS.h`, `TestIndex.h`, `TestTU.h`, and `index/MemIndex.h`. It also uses Clang AST attributes, Clang format style selection, clang index symbol kinds, LLVM `StringRef`/`Twine`, and GoogleTest.

It relies on local clangd test utilities for building in-memory translation units, finding annotated positions/ranges, injecting virtual files, and constructing small symbol indexes. It does not perform filesystem-wide project discovery; all source inputs are embedded in the test file or `TestTU::AdditionalFiles`.

## Integration Points

This test file connects hover behavior to:

- AST parsing and semantic symbol resolution through `TestTU::build()` and `getHover()`.
- clangd configuration through `Config::Hover.ShowAKA`, `Config::Hover.MacroContentsLimit`, and `Config::Documentation.CommentFormat`.
- index-backed documentation via a `MemIndex` built from `SymbolSlab`.
- include-provider and include-hover behavior through synthetic headers and include directives.
- clang-format style selection through `format::getLLVMStyle()`.
- LSP markup formats through `MarkupKind::PlainText` and `MarkupKind::Markdown`.

Changes to hover rendering, documentation parsing, type printing, macro expansion limits, include-cleaner/provider behavior, or AST symbol selection can all affect this file.

## Risks

- The file is large and table-driven; small behavior changes may require updating many expected `HoverInfo` fields or rendered strings.
- Some tests depend on target-specific layout. The fixed target triple reduces but does not eliminate risk from Clang type-printing or ABI changes.
- Rendered markdown expectations are exact string comparisons, so harmless presentation changes can cause noisy failures.
- Macro evaluation and invalid-code tests cover fragile compiler edges where AST shape can change across Clang revisions.
- Documentation policy tests couple hover output to Doxygen parsing rules and markdown escaping behavior.
- Provider-header tests can fail if include-cleaner/provider heuristics change independently of core hover logic.

## Test and Build Signals

These tests are part of clangd unit tests and are built with GoogleTest. Useful local signals include the `Hover.*` test cases in the clangd unittest binary, especially `Hover.Structured`, `Hover.All`, `Hover.Present`, `Hover.EvaluateMacros`, and `Hover.FunctionParameters`.

The file itself embeds all test source programs and virtual headers. Build failures usually indicate API drift in `HoverInfo`, `getHover()`, configuration structures, or test utilities. Runtime failures usually identify changed semantic hover extraction, documentation formatting, type printing, include-provider analysis, or macro/value evaluation.
