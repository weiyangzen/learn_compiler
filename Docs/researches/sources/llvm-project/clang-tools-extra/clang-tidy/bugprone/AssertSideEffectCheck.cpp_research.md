# Research: sources/llvm-project/clang-tools-extra/clang-tidy/bugprone/AssertSideEffectCheck.cpp

## Purpose
reports side effects inside configured assert macro conditions.

## Important APIs/Data Structures
- `AST_MATCHER_P2`
- `getNumArgs`
- `AssertSideEffectCheck::AssertSideEffectCheck`
- `get`
- `AssertSideEffectCheck::storeOptions`
- `AssertSideEffectCheck::registerMatchers`
- `AssertSideEffectCheck::check`
- `CheckFunctionCalls`
- `AssertMacros`
- `IgnoredFunctions`

Diagnostics and rewrite messages:
- `side effect in %0() condition discarded in release builds`

## Control Flow
The check registers AST matchers for the target pattern, binds key AST nodes by name, and receives each match in `check()`. The callback verifies semantic and source-location guards, constructs diagnostics, and attaches fix-it edits where the source range is safe.

## Dependencies
Direct includes: `"AssertSideEffectCheck.h"`, `"../utils/Matchers.h"`, `"../utils/OptionsUtils.h"`, `"clang/AST/ASTContext.h"`, `"clang/ASTMatchers/ASTMatchFinder.h"`, `"clang/Frontend/CompilerInstance.h"`, `"clang/Lex/Lexer.h"`, `"llvm/ADT/SmallVector.h"`, `"llvm/ADT/StringRef.h"`, `<string>`.

## Integration Points
Compiled into the `bugprone` clang-tidy module, registered by that module, and exercised by clang-tidy through the standard check lifecycle.

## Risks
macro expansions can make source ranges invalid or unsafe for automatic fixes.

## Test/Build Signals
Build signal: the owning module compiles and the check class links through its factory registration. Test signal: a lit test invoking `bugprone-assert-side-effect` should cover positive matches, negative matches, and diagnostic wording. Option tests should cover default and non-default configuration serialization.
