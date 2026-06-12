# Research: sources/llvm-project/clang-tools-extra/clang-tidy/llvm/PreferRegisterOverUnsignedCheck.cpp

## Purpose
Implements an LLVM migration check that replaces unsigned variables initialized from `llvm::Register` conversions with `Register` typed variables.

## Important APIs/Data Structures
Important APIs are the matcher for unsigned `valueDecl`/`varDecl` initializers containing implicit conversion from `::llvm::Register`, and `check()`'s namespace-qualification analysis.

## Control Flow
The matcher traverses as-is to find unsigned variables initialized through cleanup/cast/member-call/conversion chains on `llvm::Register`. `check()` walks enclosing declaration contexts and using-directives to decide whether `Register` needs `llvm::` qualification, then emits a diagnostic and replaces the variable type source range.

## Dependencies
Depends on Clang AST matchers, `VarDecl`, `QualType`, namespace declaration APIs, and `FixItHint`.

## Integration Points
Registered as `llvm-prefer-register-over-unsigned`. It supports LLVM codebase migration toward the stronger `llvm::Register` abstraction.

## Risks
The matcher is specialized to one initialization shape and may miss equivalent conversions. The fix-it replaces only the declared type range and assumes the initializer remains valid after type change.

## Test/Build Signals
Build signal is LLVM module compilation. Tests should cover variables inside/outside namespace `llvm`, using-directives, unsigned aliases if applicable, and non-Register unsigned initializers that must not warn.
