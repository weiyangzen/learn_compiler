# Research: sources/llvm-project/clang-tools-extra/clang-tidy/performance/TypePromotionInMathFnCheck.cpp

## Purpose
This implementation detects float arguments promoted through double math functions and suggests single-precision alternatives. It belongs to the `performance` clang-tidy area and participates in the normal ClangTidyCheck matcher/diagnostic lifecycle. The file is 195 lines long in this checkout.

## Important APIs/data structures
- includes `"TypePromotionInMathFnCheck.h"`, `"clang/AST/ASTContext.h"`, `"clang/ASTMatchers/ASTMatchFinder.h"`, `"clang/Frontend/CompilerInstance.h"`, `"clang/Lex/Preprocessor.h"`, `"llvm/ADT/StringSet.h"`
- defines methods: `TypePromotionInMathFnCheck::registerPPCallbacks`, `TypePromotionInMathFnCheck::storeOptions`, `TypePromotionInMathFnCheck::registerMatchers`, `TypePromotionInMathFnCheck::check`, `FixItHint::CreateReplacement`, `TypePromotionInMathFnCheck::TypePromotionInMathFnCheck`
- uses clang-tidy options: `Options.store(Opts, "IncludeStyle", IncludeInserter.getStyle())`
- diagnostic: "call to '%0' promotes float to double"
- defines local AST matcher helpers with `AST_MATCHER`/`AST_MATCHER_P` macros.

## Control flow
- registers matcher: callExpr(callee(functionDecl(OneDoubleArgFns, parameterCountIs(1), HasBuiltinTyParam(0, DoubleTy))), HasBuiltinTyArg(0, FloatTy)) .bind("call"), this)
- registers matcher: callExpr(callee(functionDecl(TwoDoubleArgFns, parameterCountIs(2), HasBuiltinTyParam(0, DoubleTy), HasBuiltinTyParam(1, DoubleTy))), HasBuiltinTyArg(0, FloatTy), HasBuiltinTyArg(1, FloatTy)) .bind("call"), this)
- registers matcher: callExpr(callee(functionDecl(hasName("::fma"), parameterCountIs(3), HasBuiltinTyParam(0, DoubleTy), HasBuiltinTyParam(1, DoubleTy), HasBuiltinTyParam(2, DoubleTy))), HasBuiltinTyArg(0, FloatTy), HasBuiltinTyArg(1, FloatTy), HasBuiltinTyArg(2, FloatTy)) .bind("...
- registers matcher: callExpr(callee(functionDecl( hasName("::frexp"), parameterCountIs(2), HasBuiltinTyParam(0, DoubleTy), hasParameter(1, parmVarDecl(hasType(pointerType( pointee(isBuiltinType(IntTy)))))))), HasBuiltinTyArg(0, FloatTy)) .bind("call"), this)
- hooks preprocessor callbacks through `registerPPCallbacks` for include/directive-level analysis.
- runs during AST matcher registration and binds matched nodes for `check` callbacks.
- the `check` path retrieves bound AST nodes, validates source locations and types, then emits diagnostics and optional fix-its.
- persists configurable options so `.clang-tidy` settings round-trip through clang-tidy configuration.

## Dependencies
- source-level include dependency `"TypePromotionInMathFnCheck.h"`
- source-level include dependency `"clang/AST/ASTContext.h"`
- source-level include dependency `"clang/ASTMatchers/ASTMatchFinder.h"`
- source-level include dependency `"clang/Frontend/CompilerInstance.h"`
- source-level include dependency `"clang/Lex/Preprocessor.h"`
- source-level include dependency `"llvm/ADT/StringSet.h"`
- depends on Clang AST matcher APIs for pattern detection.
- depends on lexer/source-manager utilities for precise source ranges and fix-it text.
- uses clang-tidy utility helpers from the local tooling support libraries.
- depends on preprocessor callback APIs instead of only AST traversal.

## Integration points
- paired header declares `TypePromotionInMathFnCheck` for module registration and external construction by clang-tidy factories.
- integrates with preprocessing before semantic AST checks by observing includes or pragmas directly.

## Risks
- fix-it correctness depends on valid source ranges, spelling locations, and macro handling; bad ranges can produce invalid edits.
- language-standard gating affects whether matchers should run and whether suggested replacement APIs exist.
- type matching can create false positives/negatives around aliases, templates, dependent types, and implicit conversions.

## Test/build signals
- this research was limited to `sources/llvm-project/clang-tools-extra/clang-tidy/performance/TypePromotionInMathFnCheck.cpp` and did not inspect external tests or unlisted project files.
- implementation build signal is compile/link success through its module target plus clang-tidy runtime behavior when the registered check is enabled.
- diagnostic strings and fix-it paths should be covered by clang-tidy style regression tests, though those tests are outside the listed source set.
- option parsing should be tested with default and configured `.clang-tidy` values.
