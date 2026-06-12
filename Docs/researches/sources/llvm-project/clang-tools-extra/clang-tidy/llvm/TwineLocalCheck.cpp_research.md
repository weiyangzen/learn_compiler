# Research: sources/llvm-project/clang-tools-extra/clang-tidy/llvm/TwineLocalCheck.cpp

## Purpose
Implements a check that warns about local `llvm::Twine` variables because `Twine` often references temporary storage and can cause use-after-free bugs.

## Important APIs/Data Structures
Important APIs are the `TwineType` matcher, the `varDecl` matcher excluding parameters, and `check()`'s initializer peeling and fix-it generation.

## Control Flow
The matcher binds non-parameter variables with type `::llvm::Twine`. `check()` always emits a diagnostic. If there is an initializer, it ignores implicit nodes and unwraps constructor arguments. If the initializer is also a real Twine, it replaces the declared type with `std::string`, wraps the initializer, and appends `.str()`. If the initializer has a different concrete type, it replaces the declared type with that initializer type string.

## Dependencies
Depends on Clang AST matchers, `ASTContext`, `Lexer`, type printing, source ranges, and fix-it hints.

## Integration Points
Registered as `llvm-twine-local`. It enforces an LLVM API lifetime rule rather than a general C++ style rule.

## Risks
Fix-its depend on clean source ranges and type printing. The replacement may require appropriate includes or namespace qualification in some contexts, which this check does not insert.

## Test/Build Signals
Build signal is LLVM module compilation. Tests should cover Twine locals with direct Twine initializers, implicit conversions, no initializer, parameters, and source range correctness for `.str()` insertion.
