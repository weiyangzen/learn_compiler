# Research: sources/llvm-project/clang-tools-extra/clang-tidy/modernize/AvoidBindCheck.cpp

## Purpose
Implements `modernize-avoid-bind`, diagnosing `std::bind` and `boost::bind` and, when safe, replacing them with equivalent C++14 generic lambdas.

## Important APIs/data structures
Local enums classify bind arguments, capture modes, capture expressions, callable types, and callable materialization. `BindArgument`, `CallableInfo`, and `LambdaProperties` carry source text, captures, placeholders, callable declarations, return behavior, and fix-it eligibility. The implementation uses `Lexer::getSourceText`, AST matchers, `llvm::Regex`, `StringSet`, and raw string streams.

## Control flow
`registerMatchers` binds calls to `boost::bind` or `std::bind` and the callable argument. `check` computes `LambdaProperties`, emits a diagnostic, and returns early if fix-its are unsupported. Helper flow classifies the callable, builds argument records, detects placeholders, captures locals, members, `this`, `std::ref`, and call expressions, rejects nested bind/ref and repeated placeholders, emits captures and parameter lists, then prints the lambda body.

## Dependencies
Depends on clang AST/lexer APIs and LLVM containers/formatting. It relies on AST type information for callable detection and on exact source tokens for replacements.

## Integration points
The paired header exposes the check and `PermissiveParameterList` option. Generated replacements integrate with clang-tidy diagnostics and source ranges.

## Risks
Fix-it correctness is sensitive to placeholder order, reference semantics, member-function object arguments, overloaded call operators, and initializer/capture source text. The check intentionally withholds fixes when declarations or materialization cannot be determined.

## Test/build signals
Requires C++14 support. Tests should cover `std` and `boost`, member functions, function objects, `std::ref`, unused and repeated placeholders, permissive parameter lists, call-expression captures, and no-fix diagnostics.
