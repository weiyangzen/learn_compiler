# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/readability/redundant-smartptr-get-macros.cpp

## Purpose
Tests `readability-redundant-smartptr-get` with `IgnoreMacros: false`, ensuring macro-expanded `.get()` calls can be diagnosed when explicitly enabled.

## Important APIs/Data Structures
Includes `<memory>`, defines macro `MACRO(p) p.get()`, and uses a smart pointer in a positive fixture.

## Control Flow
The macro expands to a redundant `get()` call. Because macro ignoring is disabled, the check should report a warning at the macro use/expansion location.

## Dependencies
Depends on standard smart pointer declarations, macro location handling, and clang-tidy option parsing.

## Integration Points
Option-specific companion to the main smart-pointer get test.

## Risks
Diagnosing macro expansions can be noisy or unfixable. This file ensures the opt-in path reports without pretending every macro case is safe to rewrite.

## Test/Build Signals
Passing requires the expected warning for the macro-origin redundant `get()` call.
