# Research: sources/gcc/libstdc++-v3/testsuite/20_util/aligned_union/requirements/alias_decl.cc

## Purpose
This file is a libstdc++ testsuite case for `std::aligned_union` layout and deprecation behavior. It is scoped to the listed source only and exists to catch regressions in the library surface exercised here rather than to model the whole subsystem. The strongest compile-time checks include `is_same<typename aligned_union<0, char, int>::type, aligned_union_t<0, char, int>>(), "aligned_union_t"`.

## Important APIs/Data Structures
- Representative checks: `is_same<typename aligned_union<0, char, int>::type, aligned_union_t<0, char, int>>(), "aligned_union_t"`.

## Control Flow
There is no meaningful runtime flow. The compiler and testsuite driver validate declarations, template instantiations, `static_assert`s, and any expected diagnostics during the configured compile or preprocess phase.

## Dependencies
- Headers pulled in directly: `type_traits`.

## Integration Points
- dg directives tie the file into the libstdc++ harness: `dg-do compile { target c++14 `; `dg-warning "deprecated" "" { target c++23 `.
- Expected-diagnostic matching is part of the contract: `deprecated`.

## Risks
- Because the file is compile or preprocess oriented, it checks interface shape and diagnostics more than deep runtime behavior.
- Expected-warning and expected-error tests are sensitive to wording and standard-mode drift, so harness failures can come from diagnostic changes as well as semantic regressions.

## Test/Build Signals
- Mode: `compile { target c++14` under c++14, c++23.
- Raw signals seen in the file: 1 `static_assert`, 0 `VERIFY`, 1 expected diagnostic markers.
- Build surface: `type_traits`.
