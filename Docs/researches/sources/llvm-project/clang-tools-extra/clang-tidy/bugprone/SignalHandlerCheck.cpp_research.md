# Research: sources/llvm-project/clang-tools-extra/clang-tidy/bugprone/SignalHandlerCheck.cpp

## Purpose
Analyzes functions installed with `signal()` and reports operations that are not allowed or cannot be proven async-signal-safe, including unsafe standard calls and pre-C++17 C++ constructs.

## Important APIs/Data Structures
`SignalHandlerCheck` stores an `AsyncSafeFunctionSetKind`, conforming function sets, `CallGraph`, recursive checking helpers, standard function safety lookup, and call-chain reporting. Includes visible here: `SignalHandlerCheck.h`, `clang/ASTMatchers/ASTMatchFinder.h`, `llvm/ADT/DepthFirstIterator.h`, `llvm/ADT/STLExtras.h`. Defined functions/methods include `SignalHandlerCheck::SignalHandlerCheck`, `SignalHandlerCheck::storeOptions`, `SignalHandlerCheck::isLanguageVersionSupported`, `SignalHandlerCheck::registerMatchers`, `SignalHandlerCheck::check`, `SignalHandlerCheck::checkFunction`, `SignalHandlerCheck::checkFunctionCPP14`, `SignalHandlerCheck::isStandardFunctionAsyncSafe`, `SignalHandlerCheck::reportHandlerChain`. Declared classes include `name`, `names`. Option keys/constants referenced here include `,
                                       AsyncSafeFunctionSetKind::POSIX)) {
  if (AsyncSafeFunctionSet == AsyncSafeFunctionSetKind::Minimal)
    ConformingFunctions.insert_range(MinimalConformingFunctions);
  else
    ConformingFunctions.insert_range(POSIXConformingFunctions);
}

void SignalHandlerCheck::storeOptions(ClangTidyOptions::OptionMap &Opts) {
  Options.store(Opts, `. This file registers 1 matcher callback(s) with `Finder->addMatcher`. Custom AST matchers declared here include `FunctionDecl, isStandard`. Diagnostic fragments include: `lambda function is not allowed as signal handler (until C++17)`; `standard function %0 may not be `; `cannot verify that external function %0 is `; `functions without C linkage are not allowed as signal `.

## Control Flow
The matcher finds `::signal` handler arguments; `check()` validates lambdas, function handlers, builds/traverses call graph nodes, checks each reachable function, and emits primary diagnostics plus chain notes.

## Dependencies
Depends on Clang AST matchers, `clang/Analysis/CallGraph`, depth-first iterators, `llvm::StringSet`, option enum mapping, source-range utilities, and language-version checks. Includes visible here: `SignalHandlerCheck.h`, `clang/ASTMatchers/ASTMatchFinder.h`, `llvm/ADT/DepthFirstIterator.h`, `llvm/ADT/STLExtras.h`. Defined functions/methods include `SignalHandlerCheck::SignalHandlerCheck`, `SignalHandlerCheck::storeOptions`, `SignalHandlerCheck::isLanguageVersionSupported`, `SignalHandlerCheck::registerMatchers`, `SignalHandlerCheck::check`, `SignalHandlerCheck::checkFunction`, `SignalHandlerCheck::checkFunctionCPP14`, `SignalHandlerCheck::isStandardFunctionAsyncSafe`, `SignalHandlerCheck::reportHandlerChain`. Declared classes include `name`, `names`. Option keys/constants referenced here include `,
                                       AsyncSafeFunctionSetKind::POSIX)) {
  if (AsyncSafeFunctionSet == AsyncSafeFunctionSetKind::Minimal)
    ConformingFunctions.insert_range(MinimalConformingFunctions);
  else
    ConformingFunctions.insert_range(POSIXConformingFunctions);
}

void SignalHandlerCheck::storeOptions(ClangTidyOptions::OptionMap &Opts) {
  Options.store(Opts, `. This file registers 1 matcher callback(s) with `Finder->addMatcher`. Custom AST matchers declared here include `FunctionDecl, isStandard`. Diagnostic fragments include: `lambda function is not allowed as signal handler (until C++17)`; `standard function %0 may not be `; `cannot verify that external function %0 is `; `functions without C linkage are not allowed as signal `.

## Integration Points
Integrates deeply with clang-tidy analysis by combining AST matching and call-graph traversal; options choose between minimal and POSIX async-safe function sets.

## Risks
Call-graph incompleteness, external functions, overloaded declarations, and standard-library recognition can cause conservative warnings or missed unsafe calls; C++ construct filtering differs before and after C++17.

## Test/Build Signals
Signals include enum option serialization, C++ language gating, diagnostics for lambdas/external calls/standard calls, and note chains from handler registration to unsafe callee.
