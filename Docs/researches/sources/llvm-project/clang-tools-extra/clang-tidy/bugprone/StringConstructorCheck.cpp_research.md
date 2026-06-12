# Research: sources/llvm-project/clang-tools-extra/clang-tidy/bugprone/StringConstructorCheck.cpp

## Purpose
Detects suspicious `std::basic_string` construction, including swapped fill parameters, negative or overly large lengths/positions, literal length overflows, and construction from null pointers.

## Important APIs/Data Structures
`StringConstructorCheck` stores `WarnOnLargeLength`, `LargeLengthThreshold`, configured `StringNames`, and whether `bugprone-stringview-nullptr` is enabled; it defines an integer threshold matcher. Includes visible here: `StringConstructorCheck.h`, `../utils/OptionsUtils.h`, `clang/AST/ASTContext.h`, `clang/ASTMatchers/ASTMatchFinder.h`, `clang/Tooling/FixIt.h`. Defined functions/methods include `StringConstructorCheck::StringConstructorCheck`, `StringConstructorCheck::storeOptions`, `StringConstructorCheck::registerMatchers`, `StringConstructorCheck::check`, `tooling::fixit::createReplacement`. Option keys/constants referenced here include `, true)),
      LargeLengthThreshold(Options.get(`, `, DefaultStringNames))) {}

void StringConstructorCheck::storeOptions(ClangTidyOptions::OptionMap &Opts) {
  Options.store(Opts, `. This file registers 4 matcher callback(s) with `Finder->addMatcher`. Custom AST matchers declared here include `IntegerLiteral, isBiggerThan, unsigned, N`. Diagnostic fragments include: `string constructor parameters are probably swapped;`; `constructor creating an empty string`; `negative value used as length parameter`; `negative value used as position of the `.

## Control Flow
The matcher set covers fill constructors, literal pointer-length constructors, pointer-position-length constructors, and null pointer constructors; `check()` emits diagnostics selected by bound nodes and option state.

## Dependencies
Uses AST matchers, option parsing, integer literals, string literal analysis, constructor calls, and clang-tidy diagnostics. Includes visible here: `StringConstructorCheck.h`, `../utils/OptionsUtils.h`, `clang/AST/ASTContext.h`, `clang/ASTMatchers/ASTMatchFinder.h`, `clang/Tooling/FixIt.h`. Defined functions/methods include `StringConstructorCheck::StringConstructorCheck`, `StringConstructorCheck::storeOptions`, `StringConstructorCheck::registerMatchers`, `StringConstructorCheck::check`, `tooling::fixit::createReplacement`. Option keys/constants referenced here include `, true)),
      LargeLengthThreshold(Options.get(`, `, DefaultStringNames))) {}

void StringConstructorCheck::storeOptions(ClangTidyOptions::OptionMap &Opts) {
  Options.store(Opts, `. This file registers 4 matcher callback(s) with `Finder->addMatcher`. Custom AST matchers declared here include `IntegerLiteral, isBiggerThan, unsigned, N`. Diagnostic fragments include: `string constructor parameters are probably swapped;`; `constructor creating an empty string`; `negative value used as length parameter`; `negative value used as position of the `.

## Integration Points
Runs in C++ and coordinates with `bugprone-stringview-nullptr` to avoid duplicate nullptr diagnostics for string_view-like constructors.

## Risks
Configured string type names must match project aliases; large-length thresholds are heuristic; constructor overload resolution can make source-level intent ambiguous.

## Test/Build Signals
Signals include option serialization, default string names, large threshold handling, null diagnostics, and distinct matcher bindings for each constructor pattern.
