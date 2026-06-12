# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/modernize/replace-auto-ptr.cpp

## Purpose
This file tests `modernize-replace-auto-ptr`, which migrates deprecated `std::auto_ptr` uses to `std::unique_ptr` and inserts moves where ownership transfer requires them.

## Important APIs/Data Structures
The fixtures define `Base`, `Derived`, functions returning and accepting `std::auto_ptr`, typedefs, using declarations, templates, nested `auto_ptr`, local variables, namespace-qualified references, and shadowing types named `auto_ptr`. The test also expects insertion of `<utility>` for `std::move` support.

## Control Flow
The checker scans declarations, typedefs, using declarations, variable definitions, constructor-style temporaries, assignments, function calls, returns, and template instantiations. `CHECK-MESSAGES` marks deprecated `auto_ptr` occurrences, and `CHECK-FIXES` verifies replacement with `std::unique_ptr` plus ownership-preserving move expressions where needed.

## Dependencies
The file includes `<memory>` and relies on clang-tidy's ability to distinguish the standard `std::auto_ptr` from unrelated templates. The fix verification also depends on include insertion logic for `<utility>`.

## Integration Points
It connects type replacement, expression rewriting, include insertion, namespace lookup, using declarations, templates, and smart-pointer transfer semantics. The file is a bridge between AST matching and textual source rewriting for a deprecated standard-library type.

## Risks
False positives on non-standard `auto_ptr` declarations, missed nested occurrences, incorrect include insertion, and missing `std::move` in transfer contexts are the main risks. Rewriting template-dependent code and preserving whitespace around `std :: auto_ptr < T >` are also fragile.

## Test/Build Signals
The `RUN` line invokes `%check_clang_tidy %s modernize-replace-auto-ptr %t`. The first fix check expects `#include <utility>`, and the rest validate warning locations and exact `unique_ptr`/`std::move` rewrites.
