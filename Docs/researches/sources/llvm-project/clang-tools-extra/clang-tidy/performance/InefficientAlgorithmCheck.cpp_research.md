# Research: sources/llvm-project/clang-tools-extra/clang-tidy/performance/InefficientAlgorithmCheck.cpp

## Purpose
Implements `performance-inefficient-algorithm`, recommending associative-container member functions over generic STL algorithms.

## Important APIs/Data Structures
Important helpers include `areTypesCompatible`, matchers for `std::find/count/equal_range/lower_bound/upper_bound`, associative container template specializations, and bound container/parameter expressions.

## Control Flow
Matcher detects algorithm calls over `container.begin(), container.end(), value`. `check` identifies container kind, validates key/value and comparator compatibility, skips unsupported unordered bound algorithms, and optionally replaces calls with `container.method(value)` for non-map compatible cases.

## Dependencies
Depends on AST matchers, AST context/type APIs, and lexer source extraction for fix-it text.

## Integration Points
Integrated as a C++ performance check with source-spelled traversal.

## Risks
Risks include macro range handling, comparator mismatch detection, map-like containers warning without fix, and type compatibility limited to canonical unqualified equality.

## Test/Build Signals
Tests should cover set/map/multiset/unordered variants, pointer-to-container, comparator mismatch, unordered bound skip, macro arguments, compatible/incompatible keys, and fix-it generation.
