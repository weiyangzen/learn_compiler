# Research: sources/llvm-project/clang-tools-extra/clang-tidy/bugprone/DynamicStaticInitializersCheck.cpp

Purpose
- Implements `bugprone-dynamic-static-initializers`, warning on globally stored variables in header files that may require dynamic initialization.

Important APIs/data structures
- Custom `hasConstantDeclaration` matcher checks `constexpr`, `[[clang::require_constant_initialization]]`/`ConstInitAttr`, definitions, and `evaluateValue()`.

Control flow
- Matcher binds global-storage variables that lack constant declaration; `check()` filters to presumed header locations using configured header extensions, then diagnoses.

Dependencies
- Depends on tidy file-extension utility, ASTContext, ASTMatchers, and VarDecl evaluation APIs.

Integration points
- Registered as `bugprone-dynamic-static-initializers`; header restricts to C++ without thread-safe statics.

Risks
- Header detection depends on presumed source location and header extension config; `evaluateValue()` and dependent initializers can affect false positives.

Test/build signals
- Tests should cover headers vs source files, constexpr/constinit/evaluable values, dynamic constructors, external definitions, header extension options, and language/static settings.
