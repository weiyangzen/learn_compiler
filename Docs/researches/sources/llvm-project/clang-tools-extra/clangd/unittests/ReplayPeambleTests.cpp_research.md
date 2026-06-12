# Research: sources/llvm-project/clang-tools-extra/clangd/unittests/ReplayPeambleTests.cpp

## Purpose

This file tests clangd's replay of preamble preprocessor events to clang-tidy checks. The main scenario verifies that include-like directives and skipped-file notifications from the preamble are delivered to a check's `PPCallbacks` with accurate token kinds, source offsets, filename ranges, directive spellings, and angled/quoted header information.

## Important APIs/Data Structures

- `ReplayPreamblePPCallback` derives from `PPCallbacks` and records `InclusionDirective` and `FileSkipped` events.
- `Inclusion` captures offsets, include token text, directive spelling, filename offset/text, and angled-include state.
- `ReplayPreambleCheck` derives from `tidy::ClangTidyCheck` and installs the preprocessor callback in `registerPPCallbacks`.
- `ReplayPreambleModule` registers the check in `ClangTidyModuleRegistry`.
- `rangeIs` matches a `syntax::Token` range against annotation offsets.
- Static vectors `Includes` and `SkippedFiles` collect callback observations for the test.

## Control Flow

The test registers a synthetic clang-tidy check, configures a `TestTU` with that check enabled, and supplies Objective-C source containing `#import`, `#include_next`, and `#include` directives. `Annotations` mark expected hash locations, directive ranges, filename starts, and filename contents. After `TU.build()`, the test compares the recorded callback data against the annotated source, including skipped header-name token locations and text.

## Dependencies

The file depends on clang-tidy module/check APIs, clangd config and tidy provider helpers, `ParsedAST`, `SourceCode`, `TestTU`, `Context`, Clang preprocessor callback interfaces, `syntax::Token`, LLVM annotations, and gtest/gmock. It uses `Config::Diagnostics.ClangTidy.FastCheckFilter = Loose` so the custom check can run despite not being marked as a fast check.

## Integration Points

The key integration point is between preamble parsing, clangd diagnostics/tidy execution, and clang's preprocessor callback stream. It also validates `toSourceCode` and token range reporting for filename ranges replayed from the preamble.

## Risks

- The static recording vectors are simple global state inside the anonymous namespace; additional tests would need to clear them to avoid cross-test contamination.
- Directive replay is source-location sensitive, so changes in clang preprocessor token modeling, header-name token ranges, or include directive callbacks can break this test.
- The file name is `ReplayPeambleTests.cpp`, preserving the current spelling in the repository; tooling that assumes `Preamble` in paths could miss it.

## Test/Build Signals

The suite contains one focused gtest, `ReplayPreambleTest.IncludesAndSkippedFiles`. Passing it indicates that clangd still replays preamble include and skipped-file events to clang-tidy callbacks in a form consistent with source text and token locations.
