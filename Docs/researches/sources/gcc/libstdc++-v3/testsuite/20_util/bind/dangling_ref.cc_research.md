# Research: sources/gcc/libstdc++-v3/testsuite/20_util/bind/dangling_ref.cc

## Purpose
This file is a libstdc++ testsuite case for `std::bind` call wrappers, placeholders, cv/ref propagation, and regressions. It is scoped to the listed source only and exists to catch regressions in the library surface exercised here rather than to model the whole subsystem. The file relies on successful parsing or expected diagnostics more than on a large executable body.

## Important APIs/Data Structures
- Primary library APIs: `std::bind`.

## Control Flow
There is no meaningful runtime flow. The compiler and testsuite driver validate declarations, template instantiations, `static_assert`s, and any expected diagnostics during the configured compile or preprocess phase.

## Dependencies
- Headers pulled in directly: `functional`.

## Integration Points
- dg directives tie the file into the libstdc++ harness: `dg-do compile { target c++11 `; `dg-additional-options "-Wsystem-headers" `; `dg-error "dangling reference" "" { target { c++14_down `; `dg-error "reference to temporary" "" { target { c++14_down `; `dg-error "no matching function" "" { target c++17 `; `dg-error "enable_if" "" { target c++17 `.
- Expected-diagnostic matching is part of the contract: `here`, `dangling reference`, `reference to temporary`, `no matching function`.

## Risks
- Because the file is compile or preprocess oriented, it checks interface shape and diagnostics more than deep runtime behavior.
- Expected-warning and expected-error tests are sensitive to wording and standard-mode drift, so harness failures can come from diagnostic changes as well as semantic regressions.

## Test/Build Signals
- Mode: `compile { target c++11` under c++11, c++14, c++17.
- Raw signals seen in the file: 0 `static_assert`, 0 `VERIFY`, 5 expected diagnostic markers.
- Build surface: `functional`.
