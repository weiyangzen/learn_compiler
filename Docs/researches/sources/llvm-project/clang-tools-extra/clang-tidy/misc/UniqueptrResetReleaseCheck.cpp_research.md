# Research: sources/llvm-project/clang-tools-extra/clang-tidy/misc/UniqueptrResetReleaseCheck.cpp

## Purpose
Implements a C++11 check that rewrites `unique_ptr::reset(other.release())` into unique pointer assignment, usually with `std::move`.

## Important APIs/Data Structures
The matcher binds `reset` and `release` member expressions, receiver expressions, and the left/right `std::unique_ptr` class template specializations. `getDeleterForUniquePtr` and `areDeletersCompatible` compare deleter template arguments. `utils::IncludeInserter` adds `<utility>` when `std::move` is needed.

## Control Flow
The constructor initializes include insertion style. `registerPPCallbacks` registers the include inserter. `registerMatchers` matches `reset(release())` on `std::unique_ptr`. `check` rejects incompatible deleters, decides whether assignment needs `std::move` based on arrow access and value category, emits replacements for member-call syntax, and optionally inserts `<utility>`.

## Dependencies
Uses clang AST matchers, class template specialization APIs, lexer/source ranges, and clang-tidy include insertion utilities.

## Integration Points
Registered as `misc-uniqueptr-reset-release`; C++11 only and configured by `IncludeStyle`.

## Risks
Deleter compatibility is heuristic, especially for templates such as `std::default_delete<Base>` versus `Derived`. Source replacements must handle pointer-to-unique_ptr receivers and prvalues correctly.

## Test/Build Signals
Tests should cover object and pointer receivers, prvalue and lvalue RHS, same/different deleters, default_delete conversions, `<utility>` insertion, and include style options.
