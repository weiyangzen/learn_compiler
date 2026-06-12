# Research: sources/llvm-project/clang-tools-extra/clang-tidy/bugprone/ThrowingStaticInitializationCheck.cpp

## Purpose
Reports static or thread-local initialization paths that may throw, because throwing during static initialization can terminate the program or create startup hazards.

## Important APIs/Data Structures
`ThrowingStaticInitializationCheck` uses AST matchers over variable declarations and initializer expressions to find potentially throwing construction or calls. Includes visible here: `ThrowingStaticInitializationCheck.h`, `../utils/Matchers.h`, `../utils/OptionsUtils.h`, `clang/AST/ASTContext.h`, `clang/ASTMatchers/ASTMatchFinder.h`. Defined functions/methods include `ThrowingStaticInitializationCheck::ThrowingStaticInitializationCheck`, `utils::options::parseStringList`, `ThrowingStaticInitializationCheck::storeOptions`, `utils::options::serializeStringList`, `ThrowingStaticInitializationCheck::registerMatchers`, `ThrowingStaticInitializationCheck::check`. Option keys/constants referenced here include `, `. This file registers 1 matcher callback(s) with `Finder->addMatcher`. Diagnostic fragments include: `initialization of %0 with %select{static|thread_local}1 storage `; `possibly throwing %select{constructor|function}0 declared here`.

## Control Flow
Matcher registration binds static-storage variables with throwing initializers; `check()` reports the declaration or initializer that can throw.

## Dependencies
Uses AST matchers, variable declarations, exception-specification/noexcept information, initializer expressions, and clang-tidy diagnostics. Includes visible here: `ThrowingStaticInitializationCheck.h`, `../utils/Matchers.h`, `../utils/OptionsUtils.h`, `clang/AST/ASTContext.h`, `clang/ASTMatchers/ASTMatchFinder.h`. Defined functions/methods include `ThrowingStaticInitializationCheck::ThrowingStaticInitializationCheck`, `utils::options::parseStringList`, `ThrowingStaticInitializationCheck::storeOptions`, `utils::options::serializeStringList`, `ThrowingStaticInitializationCheck::registerMatchers`, `ThrowingStaticInitializationCheck::check`. Option keys/constants referenced here include `, `. This file registers 1 matcher callback(s) with `Finder->addMatcher`. Diagnostic fragments include: `initialization of %0 with %select{static|thread_local}1 storage `; `possibly throwing %select{constructor|function}0 declared here`.

## Integration Points
Runs as a C++ clang-tidy check at declaration sites, complementing compiler exception-spec analysis.

## Risks
Potential-throw analysis is conservative; project startup patterns may intentionally allow termination; wrappers and constexpr/noexcept propagation affect precision.

## Test/Build Signals
Signals include matcher recognition of static storage, throwing initializer classification, and diagnostics on variable initialization.
