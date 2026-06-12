# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/modernize/type-traits.cpp

## Purpose
This file tests `modernize-type-traits`, which rewrites C++14 type traits from `typename trait<...>::type` to `trait_t<...>` and C++17 value traits from `trait<...>::value` to `trait_v<...>`.

## Important APIs/Data Structures
The test defines minimal `std::is_const`, `std::is_same`, `std::enable_if`, `std::enable_if_t`, `std::remove_reference`, `std::common_type`, inline namespace `__std_lib_version1::add_const`, and extension namespace traits. It also uses macros, namespace aliases, implicitly instantiated constructors, and local templates.

## Control Flow
Multiple `RUN` lines execute C++14, C++14 with `IgnoreMacros: true`, and C++17-or-later modes. The file then checks type-template rewrites, variable-template rewrites, spacing preservation, macro behavior with suffix-specific checks, inline namespace handling, namespace aliases, and instantiation-sensitive cases.

## Dependencies
The file avoids real standard headers by defining minimal `std` traits locally. It depends on clang-tidy's language-standard gating and trait name recognition.

## Integration Points
It exercises checker options, standard-version selection, macro handling, inline namespace canonicalization, namespace aliases, and fix-it generation across declarations, aliases, and expressions. It is the main integration point for trait modernization behavior.

## Risks
Incorrect rewrites can affect non-standard traits, break macro definitions, mishandle inline namespace spelling, or rewrite `_v` forms in C++14 where they are not available. Spacing around templates and implicit instantiations are additional fragile areas.

## Test/Build Signals
The `RUN` lines use `%check_clang_tidy -std=c++14`, a macro-ignore configuration, and `-std=c++17-or-later` with multiple check suffixes. Passing requires the expected `_t` and `_v` fixes only in the enabled language/configuration combinations.
