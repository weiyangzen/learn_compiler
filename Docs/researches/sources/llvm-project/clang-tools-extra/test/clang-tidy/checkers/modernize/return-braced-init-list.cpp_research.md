# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/modernize/return-braced-init-list.cpp

## Purpose
This file tests `modernize-return-braced-init-list`, which removes repeated return types by replacing `return T(args);` with `return {args};` when the function return type is already known.

## Important APIs/Data Structures
The fixtures include classes `Foo`, `Bar`, `Baz`, `Quux`, `Saz`, `Taz`, `MultiSaz`, `Vol`, and `Gaz`, plus `std::vector` return cases, templates, lambdas, macros, and constructors with explicit/reference/volatile-related parameters. The relevant syntax is return statements containing temporary construction of the declared return type.

## Control Flow
The checker runs in C++11-or-later mode. Positive examples expect warnings and braced return fixes; negative examples include macro construction, derived-to-base returns, initializer-list-sensitive vector construction, templates where the exact return type is dependent, and already-braced returns.

## Dependencies
The file includes `<vector>` and otherwise defines local classes. It depends on semantic type comparison between the returned temporary and the function's declared return type.

## Integration Points
It connects return statement matching, constructor argument extraction, template awareness, lambda return type handling, and fix-it generation. It also documents interactions with initializer-list overload ambiguity and derived return expressions.

## Risks
The checker can change overload resolution when replacing parentheses with braces, especially for `std::vector`, initializer-list constructors, explicit constructors, or dependent return types. Macro-generated construction must not be rewritten unsafely.

## Test/Build Signals
The `RUN` line is `%check_clang_tidy -std=c++11-or-later %s modernize-return-braced-init-list %t`. Expected signals are warnings on safe direct temporary returns and exact `return {...};` replacements.
