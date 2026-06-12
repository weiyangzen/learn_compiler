# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/modernize/use-emplace.cpp

## Purpose
This is the main regression suite for `modernize-use-emplace`. It verifies conversion from `push`, `push_back`, and `push_front` to the matching emplace operation, and removal of unnecessary temporaries already passed to emplace functions.

## Important APIs/Data Structures
The fixtures include many standard containers, container adapters, a custom `llvm::LikeASmallVector`, tuple-like configuration for `std::pair`, `std::tuple`, and `test::Single`, factory functions such as `std::make_pair`, `std::make_tuple`, and `test::MakeSingle`, pointer/member access cases, aliases, macros, private/protected constructors, aggregate-like structs, bit-fields, initializer-list-sensitive types, and non-trivial aggregate fixtures.

## Control Flow
The checker runs with configured container and tuple type lists. Early sections test `push_back` conversions for user types, pairs, tuples, custom tuple-like objects, and other containers. Later sections test macro behavior, aggregation and bit-field negatives, private constructor suppression, emplace-call temporary removal for all STL emplace APIs, aliases, possible false positives, braced-init temporary handling, and pointer-to-container calls.

## Dependencies
The file includes many standard headers: tuple, deque, forward_list, list, map, queue, set, stack, unordered containers, utility, memory, and vector. It depends on clang-tidy's type and constructibility analysis plus checker options for containers and tuple factories.

## Integration Points
It integrates call-expression matching, constructibility checks, method-name mapping, tuple/factory unwrapping, macro source handling, alias resolution, pointer/member access rewriting, STL container API coverage, and safety checks for ownership and initializer-list behavior.

## Risks
The checker can change semantics if it removes a temporary whose construction protects ownership, relies on private access, uses initializer-list overloads, touches bit-fields, or uses explicit factory template arguments. Container adapters and associative containers also have different emplace signatures, so method mapping and argument slicing are high-risk.

## Test/Build Signals
The `RUN` line invokes `%check_clang_tidy %s modernize-use-emplace %t` with configured `ContainersWithPushBack`, `TupleTypes`, and `TupleMakeFunctions`. Passing requires a large set of warnings and fixes for safe conversions, plus silence for documented false-positive risks.
