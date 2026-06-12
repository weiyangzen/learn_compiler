# Research: sources/llvm-project/clang-tools-extra/clangd/unittests/ConfigYAMLTests.cpp

## Purpose

This file tests YAML parsing into `config::Fragment` structures. It validates accepted syntactic forms, source ranges, diagnostics, invalid documents, and schema coverage for config blocks.

## Important APIs and Data Structures

- `Fragment::parseYAML()` is the primary API under test.
- `Fragment` subblocks tested include `If`, `CompileFlags`, `Index`, `Diagnostics`, `Completion`, `Hover`, `InlayHints`, `SemanticTokens`, and `Style`.
- `Located<T>` values preserve parsed value and source range; a `PrintTo` overload improves gtest output.
- Matchers `val` and `PairVal` compare located scalar values and located key/value pairs.
- `CapturedDiags`, `toRange()`, and `llvm::Annotations` verify diagnostic locations and stored ranges.

## Control Flow

Tests pass YAML strings to `parseYAML()`, inspect returned fragments, and compare emitted diagnostics. They cover multi-document YAML, flow/block forms, block scalars, unknown keys, syntax errors, invalid top-level shapes, external index shorthand and mapping forms, booleans, scalar lists, clang-tidy check options, include-cleaner settings, hover/inlay/semantic token options, and style header lists.

## Dependencies

The file depends on `Annotations.h`, `ConfigFragment.h`, `ConfigTesting.h`, `Protocol.h`, LLVM string/source-location utilities, LLVM testing helpers, and gtest/gmock.

## Integration Points

YAML parsing is the first stage of clangd configuration. The fragments produced here are later compiled by `Fragment::compile()` and consumed by providers. Location preservation supports user-facing diagnostics and editor feedback for malformed config files.

## Risks

Schema drift can leave parser tests incomplete if new config keys are added without coverage. Unknown-key diagnostics must be warnings while syntax errors discard invalid fragments. Location tracking is sensitive to YAML parser offsets, especially flow mappings and annotated ranges. Optional scalar/list coercions need stable behavior across YAML forms.

## Test and Build Signals

Passing tests indicate clangd accepts supported YAML forms, reports useful diagnostics, and preserves source locations. Failures usually signal config schema regressions, bad diagnostic ranges, or parser behavior changes that would affect user config files.
