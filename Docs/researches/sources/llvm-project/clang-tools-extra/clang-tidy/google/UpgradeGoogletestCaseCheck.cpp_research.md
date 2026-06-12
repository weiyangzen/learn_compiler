# Research: sources/llvm-project/clang-tools-extra/clang-tidy/google/UpgradeGoogletestCaseCheck.cpp

## Purpose
Implements the `google-upgrade-googletest-case` clang-tidy check. It detects deprecated GoogleTest APIs containing `Case` or `case` and warns or rewrites them to the newer `Suite` spelling when the included GoogleTest version exposes the replacement APIs.

## Important APIs/Data Structures
Key pieces are `UpgradeGoogletestCasePPCallback`, `getNewMacroName`, `getNewMethodName`, template-location helpers, `derivedTypeHasReplacementMethod`, `getAliasNameRange`, and the check's `registerMatchers`, `registerPPCallbacks`, and `check` methods. The stateful data structure is the check-owned `MatchedTemplateLocations` set used to distinguish template definition matches from instantiation-only matches.

## Control Flow
Preprocessor callbacks first wait until a replacement macro such as `TYPED_TEST_SUITE` is defined from `gtest/gtest-typed-test.h`, then diagnose old macro spellings in expansions, `defined`, `ifdef`, `ifndef`, and undef contexts. AST matchers bind deprecated methods, using declarations, declaration references, calls, and `testing::TestCase` alias type locations while excluding GoogleTest headers. `check()` selects a replacement range, suppresses unsafe fix-its in template instantiation-only or macro-body cases, and emits a replacement when the source range can be made file-local.

## Dependencies
Depends on Clang AST matchers, `ASTContext`, `Lexer`, `PPCallbacks`, `Preprocessor`, `SourceManager`, `DiagnosticBuilder`, `FixItHint`, and LLVM containers such as `StringMap` and `DenseSet`.

## Integration Points
Registered by the Google clang-tidy module under the Google namespace. It combines preprocessor and AST matcher integration, so it participates in both token-level macro callbacks and normal clang-tidy matcher dispatch.

## Risks
False positives are guarded by checking for new GoogleTest APIs before warning, but filename suffix checks on `gtest/gtest-typed-test.h` assume normal include paths. Fix-its are intentionally withheld when a derived class already defines both old and new methods, when a template instantiation did not match in the template definition, or when source ranges are invalid due to macros.

## Test/Build Signals
Build coverage comes from the Google clang-tidy module compiling this file with Clang AST, Lex, and ASTMatchers libraries. Behavioral tests should cover macro replacements, method references, alias uses, templates, macro expansions, and old GoogleTest versions where no replacements should be emitted.
