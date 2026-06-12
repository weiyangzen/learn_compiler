# Research: sources/llvm-project/clang-tools-extra/clang-tidy/readability/RedundantPreprocessorCheck.cpp

## Purpose
Implements detection of nested redundant preprocessor directives with the same or contradictory condition, such as nested `#ifdef X` inside `#ifdef X`.

## Important APIs/Data Structures
Defines `PreprocessorEntry` with directive location and condition text. `RedundantPreprocessorCallbacks` extends `PPCallbacks` and tracks separate stacks for `#if`, `#ifdef`, and `#ifndef`. `getConditionText` uses a raw lexer to preserve condition spelling.

## Control Flow
`If`, `Ifdef`, and `Ifndef` callbacks extract condition text or macro name and call `checkMacroRedundancy`. Matching existing stack entries in the main file triggers a warning plus note. `Endif` pops the matching directive from whichever stack owns the original `IfLoc`.

## Dependencies
Uses clang preprocessor callbacks, raw lexer, source manager buffer access, `SmallVector`, and clang-tidy diagnostics.

## Integration Points
Registered as `readability-redundant-preprocessor`. It is a preprocessor-callback check, not an AST matcher check.

## Risks
Only main-file locations are diagnosed. Raw condition text comparison is spelling-sensitive, so semantically equivalent but differently spelled conditions are not caught. Stack popping depends on callback `IfLoc` fidelity.

## Test/Build Signals
Tests should cover nested `#if`, `#ifdef`, `#ifndef`, opposite conditions, includes versus main file, multiline conditions, and balanced `#endif` stack behavior.
