# Research: sources/llvm-project/clang-tools-extra/clangd/unittests/InlayHintTests.cpp

## Purpose
This file is the main clangd unit-test suite for `inlayHints()`. It verifies parameter name/reference hints, deduced type hints, aggregate designator hints, default argument hints, block-end hints, and range-restricted hint collection across ordinary calls, constructors, templates, variadics, macros, Objective-C-style pseudo object behavior, and C++20/23 constructs.

## Important APIs/Data Structures
- `inlayHints(AST, RestrictRange, InlayHintOptions)` is the behavior under test.
- `InlayHint`, `InlayHintKind`, and `InlayHintOptions` model generated labels, kind, ranges, padding, and client-facing options.
- `ExpectedHint` stores an expected label, an annotation range name, and the expected side.
- `HintMatcher` compares `joinLabels()`, padding derived from leading/trailing spaces in the expected label, and `Annotations` ranges.
- `hintsOfKind()` filters all hints by kind for focused assertions.
- Helper wrappers such as `assertParameterHints()`, `assertTypeHints()`, `assertDesignatorHints()`, and `assertBlockEndHintsWithOpts()` build `TestTU` ASTs and apply config toggles.
- `noHintsConfig()` disables all hint families and is used as a cross-cutting guard that config suppression stays effective.

## Control Flow
Most tests provide annotated source, build a `TestTU`, call `inlayHints()`, filter by kind, and compare ordered hints with `ElementsAre(HintMatcher(...))`. The generic helpers also rebuild configuration context with `WithContextValue` for features disabled by default, such as designator and block-end hints. Large parameter-hint sections exercise direct calls, declarations versus definitions, references, forwarding and variadic resolution, operator calls, constructors, member initialization, builtin calls, comments, and macro cases. Later sections exercise type deduction, default arguments, designators, restricted ranges, and block-end label printing.

## Dependencies
The test depends on clangd testing utilities `Annotations`, `TestTU`, `TestWorkspace`, and `XRefs`, clangd APIs `Config`, `InlayHints`, and `Protocol`, plus LLVM stream/string helpers and gtest/gmock. It does not define production hint logic; it validates clangd behavior through parsed ASTs.

## Integration Points
These tests are part of the clangd unittest target and protect LSP-visible inlay hint behavior. They integrate with config propagation through `Config::Key`, AST construction through `TestTU`, annotation-to-range mapping, and client option behavior through `InlayHintOptions`. The `operator<<` overload for `InlayHint` improves test diagnostics when matcher failures occur.

## Risks
- The suite encodes many exact labels and ranges, so benign presentation changes can require broad expectation updates.
- Variadic and forwarding cases are sensitive to semantic analysis details and standard library recognition of `std::forward`.
- Block-end hints depend on source layout, minimum line limits, and printed expression forms, making them sensitive to formatting and lexer/source-location changes.
- The test only checks disabled-config behavior in helper-covered paths; new hint kinds or paths must be wired into `noHintsConfig()` style coverage.

## Test/Build Signals
Successful build and execution of this unittest file signals that clangd can produce stable inlay hints from ASTs under C++23 test flags and that feature-specific config disables hint production. Failures usually identify exact missing/extra labels, wrong ranges, padding mismatches, or unexpected hints under disabled configuration.
