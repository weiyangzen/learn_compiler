# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/llvm/use-vector-utils.cpp

## Purpose
This regression test validates llvm-use-vector-utils rewrites from hand-built SmallVector loops over mapped or filtered ranges to LLVM vector utility helpers.

## Important APIs/Data Structures
- Checker under test: `llvm-use-vector-utils`.
- Top-level execution is defined by file-local `RUN` comments.
- Namespaces modeled: `llvm`, `should`.
- Types modeled: `SmallVector`, `mapped_range`, `filter_range`.
- Macros modeled: `EMPTY`.
- Callable declarations/examples include: `to_vector`, `to_vector_of`, `map_range`, `make_filter_range`, `transform`, `is_even`, `test_map_range`, `test_filter_range`, `test_inside_llvm_namespace`, `test_macro`, `test_negative`.
- Expected diagnostics are encoded with 13 `CHECK-MESSAGES` marker(s).
- Expected fixes are encoded with 13 `CHECK-FIXES` marker(s).
Representative expectations:
- `CHECK-FIXES: #include "llvm/ADT/SmallVectorExtras.h"`
- `CHECK-MESSAGES: :[[@LINE-1]]:17: warning: use 'map_to_vector'`
- `CHECK-FIXES: auto result = llvm::map_to_vector(vec, transform);`

## Control Flow
- Lit executes the `RUN` pipeline, then `%check_clang_tidy`, `clang-tidy`, or FileCheck-compatible assertions validate the checker result.
- The source alternates compact trigger examples with positive and negative expectations so the checker behavior is exercised in source order.

## Dependencies
- Depends on LLVM lit substitutions such as `%s`, `%t`, and usually `%check_clang_tidy`; FileCheck-style comments provide the oracle.

## Integration Points
- Integrated as a clang-tools-extra lit regression test for `llvm-use-vector-utils`.
- Diagnostic integration is checked through `CHECK-MESSAGES` line and text patterns.
- Fix-it integration is checked by matching rewritten output against `CHECK-FIXES` patterns.

## Risks
- Relative line markers such as `[[ @LINE ]]` are sensitive to moving examples or expectations.
- Fix checks are whitespace- and token-sensitive, especially around qualifiers, namespaces, macros, and comments.
- Macro examples cover source-location behavior; simplifying them can remove important coverage.
- Template cases can vary with language mode and delayed-template-parsing settings.
- Namespace spelling, nesting, attributes, and closing comments are part of the expected behavior.

## Test/Build Signals
- Primary `RUN` signal: `%check_clang_tidy %s llvm-use-vector-utils %t`.
- FileCheck signal includes 13 diagnostic marker(s), 13 fix marker(s).
- Local size signal: 149 source line(s).
