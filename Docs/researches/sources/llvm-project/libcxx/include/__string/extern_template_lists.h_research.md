# Research: sources/llvm-project/libcxx/include/__string/extern_template_lists.h

## Purpose
Defines macro lists of `basic_string` member functions used for libc++ explicit extern template declarations and ABI control.

## Important APIs/Data Structures
The main macros are `_LIBCPP_STRING_COMMON_EXTERN_TEMPLATE_LIST`, `_LIBCPP_STRING_V1_EXTERN_TEMPLATE_LIST`, and `_LIBCPP_STRING_UNSTABLE_EXTERN_TEMPLATE_LIST`. They accept a macro/function parameter and a character type, then enumerate `basic_string<CharT>` member signatures.

## Control Flow
There is no runtime flow. Preprocessor expansion emits declarations or definitions depending on the `Func` macro supplied by includers.

## Dependencies
Depends only on libc++ configuration and preprocessor macro expansion. The listed signatures assume `basic_string` declarations are visible where the macros are expanded.

## Integration Points
String implementation files use these lists to instantiate or declare selected ABI-stable and unstable `basic_string` symbols for supported character types.

## Risks
Stable ABI lists should rarely remove entries; changing them can alter exported symbols. The unstable list can remove functions relative to V1. Signature drift against `basic_string` declarations will cause build or ABI issues.

## Test/Build Signals
Signals are ABI and build oriented: extern-template expansion should compile for supported character types, symbol lists should match expected ABI baselines, and stable/unstable configuration should produce the intended declarations.
