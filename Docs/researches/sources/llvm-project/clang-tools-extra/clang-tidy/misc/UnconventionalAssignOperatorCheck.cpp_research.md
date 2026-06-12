# Research: sources/llvm-project/clang-tools-extra/clang-tidy/misc/UnconventionalAssignOperatorCheck.cpp

## Purpose
Implements a C++ check for assignment operators with unconventional return type, argument type, cv/virtual qualifiers, or return statements.

## Important APIs/Data Structures
The custom matcher `firstParameter` accounts for explicit object member functions. Matchers identify assignment operators, self-assignment parameter types, good `Class&`/`auto&` return types, bad self parameter reference forms, cv/virtual qualifiers, and return statements that do not return `*this`.

## Control Flow
`registerMatchers` installs separate matchers for bad return type, bad argument type, const/virtual assignment operators, and bad return statements in otherwise good assignment operators. `check` inspects which binding fired and emits the corresponding diagnostic.

## Dependencies
Uses clang AST matchers, C++ method/operator APIs, and language options for move-assignment wording.

## Integration Points
Registered as `misc-unconventional-assign-operator`; C++ only.

## Risks
Return-statement matching has to recognize several syntactic forms of returning `*this`. Explicit object member functions alter parameter indexing.

## Test/Build Signals
Tests should cover copy assignment, move assignment, pass-by-value assignment, explicit object parameters, deleted/private/implicit operators, const/virtual operators, and return statement variants.
