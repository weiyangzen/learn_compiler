# Research: sources/llvm-project/clang-tools-extra/clang-tidy/modernize/AvoidSetjmpLongjmpCheck.cpp

## Purpose
Implements `modernize-avoid-setjmp-longjmp`, warning C++ users away from `setjmp` and `longjmp` in favor of exception handling.

## Important APIs/data structures
Defines `DiagWording` and `SetJmpMacroCallbacks`, a `PPCallbacks` subclass that reports expansion of the `setjmp` macro. AST matching also binds `callExpr` callee declarations named `setjmp` or `longjmp`.

## Control flow
`registerPPCallbacks` installs the macro callback because standard `setjmp` is exposed as a macro. `registerMatchers` adds a fallback/function-call matcher. `MacroExpands` checks identifier name and diagnoses `setjmp`; `check` diagnoses matched function calls using the callee `NamedDecl`.

## Dependencies
Depends on clang preprocessor callbacks, tokens, AST matchers, compiler instance interfaces, and source locations.

## Integration points
The paired header gates the check to C++ mode. Preprocessor and AST callbacks cooperate to catch both macro and function-like implementations.

## Risks
Macro and function diagnostics may overlap on nonstandard implementations if expansion also leads to a call. The check has no fix-it because replacing control flow is semantic work.

## Test/build signals
Tests should cover macro `setjmp`, function `setjmp`, `longjmp`, C++ language gating, and diagnostic wording.
