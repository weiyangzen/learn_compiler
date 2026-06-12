# Research: sources/llvm-project/clang-tools-extra/clang-tidy/modernize/MakeSmartPtrCheck.cpp

## Purpose
Implements the shared base logic for `modernize-make-shared` and `modernize-make-unique`, converting `smart_ptr<T>(new T(...))` and `ptr.reset(new T(...))` into make-function calls.

## Important APIs/data structures
Uses bound node names for constructor calls, direct variables, reset calls, new expressions, and `PointerType`. `getNewExprName` preserves allocated type spelling and array suffix. Base state includes `IncludeInserter`, make-function header/name, `IgnoreMacros`, and `IgnoreDefaultInitialization`.

## Control flow
`registerMatchers` finds smart-pointer construction and reset patterns using subclass-provided `getSmartPointerTypeMatcher`, rejecting placement new, template instantiations, and private/protected constructors. `check` filters `new auto`, optional default initialization, and dispatches to construction or reset handling. `checkConstruct` and `checkReset` build diagnostics and outer replacements, then call `replaceNew`. `replaceNew` removes or rewrites the `new` expression depending on no initializer, paren initialization, brace initialization, array size, initializer-list constructor hazards, and aggregate/copy constructor accessibility.

## Dependencies
Depends on clang AST matchers, lexer, preprocessor, source manager, `../utils/TypeTraits.h`, and `IncludeInserter`.

## Integration points
`MakeSharedCheck` and `MakeUniqueCheck` supply smart-pointer matchers and default function names. Include insertion adds the configured header, usually `<memory>`.

## Risks
Initialization semantics are delicate. The implementation avoids many initializer-list and inaccessible constructor cases, skips macros when configured, and can suppress default-initialization rewrites to avoid value-initialization performance or behavior changes.

## Test/build signals
Tests should cover constructor and reset forms, arrays, braces/parens/no initializer, aliases, direct variable initialization, macro behavior, default initialization option, custom make function/header, inaccessible constructors, placement new, and `new auto` suppression.
