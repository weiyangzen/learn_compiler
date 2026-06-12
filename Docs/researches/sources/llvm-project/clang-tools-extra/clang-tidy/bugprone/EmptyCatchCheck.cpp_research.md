# Research: sources/llvm-project/clang-tools-extra/clang-tidy/bugprone/EmptyCatchCheck.cpp

Purpose
- Implements `bugprone-empty-catch`, warning on catch handlers with empty bodies unless configured exception names are ignored.

Important APIs/data structures
- Parses `IgnoreCatchWithKeywords` and `AllowEmptyCatchForExceptions`; uses options utilities and AST matchers for `cxxCatchStmt`/compound bodies.

Control flow
- Matcher finds empty catch blocks; `check()` filters by configured exception declaration name/type keywords before diagnosing.

Dependencies
- Depends on ASTMatchers, exception AST nodes, and tidy option utilities.

Integration points
- Registered as `bugprone-empty-catch`; C++ exception handling context is implied.

Risks
- Option matching by names/keywords can be brittle; comments or macros in empty bodies require careful matcher behavior.

Test/build signals
- Tests should cover empty/non-empty catches, catch-all, named exceptions, configured allowed exception types/names, macros, and option storage.
