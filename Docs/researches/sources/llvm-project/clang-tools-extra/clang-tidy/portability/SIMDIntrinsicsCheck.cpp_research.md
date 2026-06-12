# Research: sources/llvm-project/clang-tools-extra/clang-tidy/portability/SIMDIntrinsicsCheck.cpp

## Purpose
This implementation detects architecture-specific SIMD intrinsic usage and suggests portable alternatives when known. It belongs to the `portability` clang-tidy area and participates in the normal ClangTidyCheck matcher/diagnostic lifecycle. The file is 144 lines long in this checkout.

## Important APIs/data structures
- includes `"SIMDIntrinsicsCheck.h"`, `"clang/AST/ASTContext.h"`, `"clang/ASTMatchers/ASTMatchFinder.h"`, `"clang/Basic/TargetInfo.h"`, `"llvm/Support/Regex.h"`, `"llvm/TargetParser/Triple.h"`
- defines methods: `SIMDIntrinsicsCheck::storeOptions`, `SIMDIntrinsicsCheck::registerMatchers`, `SIMDIntrinsicsCheck::check`, `SIMDIntrinsicsCheck::SIMDIntrinsicsCheck`
- uses clang-tidy options: `Options.get("Std", "")),`; `Options.get("Suggest", false)) {}`; `Options.store(Opts, "Std", Std)`; `Options.store(Opts, "Suggest", Suggest)`
- diagnostic: "'%0' can be replaced by %1 ::simd"
- diagnostic: "'%0' is a non-portable %1 intrinsic function"
- defines local AST matcher helpers with `AST_MATCHER`/`AST_MATCHER_P` macros.

## Control flow
- registers matcher: callExpr(callee(functionDecl( matchesName("^::(_mm_|_mm256_|_mm512_|vec_)"), isVectorFunction()))) .bind("call"), this)
- runs during AST matcher registration and binds matched nodes for `check` callbacks.
- the `check` path retrieves bound AST nodes, validates source locations and types, then emits diagnostics and optional fix-its.
- persists configurable options so `.clang-tidy` settings round-trip through clang-tidy configuration.

## Dependencies
- source-level include dependency `"SIMDIntrinsicsCheck.h"`
- source-level include dependency `"clang/AST/ASTContext.h"`
- source-level include dependency `"clang/ASTMatchers/ASTMatchFinder.h"`
- source-level include dependency `"clang/Basic/TargetInfo.h"`
- source-level include dependency `"llvm/Support/Regex.h"`
- source-level include dependency `"llvm/TargetParser/Triple.h"`
- depends on Clang AST matcher APIs for pattern detection.

## Integration points
- paired header declares `SIMDIntrinsicsCheck` for module registration and external construction by clang-tidy factories.

## Risks
- language-standard gating affects whether matchers should run and whether suggested replacement APIs exist.

## Test/build signals
- this research was limited to `sources/llvm-project/clang-tools-extra/clang-tidy/portability/SIMDIntrinsicsCheck.cpp` and did not inspect external tests or unlisted project files.
- implementation build signal is compile/link success through its module target plus clang-tidy runtime behavior when the registered check is enabled.
- diagnostic strings and fix-it paths should be covered by clang-tidy style regression tests, though those tests are outside the listed source set.
- option parsing should be tested with default and configured `.clang-tidy` values.
