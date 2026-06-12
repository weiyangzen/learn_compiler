# Research: sources/gcc/libstdc++-v3/testsuite/20_util/bind/ref_neg.cc

## Purpose
This file is a libstdc++ testsuite case for `std::bind` call wrappers, placeholders, cv/ref propagation, and regressions. It is scoped to the listed source only and exists to catch regressions in the library surface exercised here rather than to model the whole subsystem. The file relies on successful parsing or expected diagnostics more than on a large executable body.

## Important APIs/Data Structures
- Primary library APIs: `std::placeholders`, `std::bind`, `std::ref`, `std::__invoke_result`, `std::enable_if`.
- Local types or aliases shaping the scenario: `Inc`.

## Control Flow
The runtime path is explicit: `main` drives `inc`, `test01`, `test02`. Each helper performs fixed assertions and the test passes only if every `VERIFY` holds.

## Dependencies
- Headers pulled in directly: `functional`.

## Integration Points
- dg directives tie the file into the libstdc++ harness: `dg-options "-fno-show-column" `; `dg-do compile { target c++11 `; `dg-prune-output "no type named 'type' in 'struct std::__invoke_result" `; `dg-prune-output "no type named 'type' in 'struct std::enable_if<false" `.
- Expected-diagnostic matching is part of the contract: `no match`, `no type named 'type' in 'struct std::__invoke_result`, `no type named 'type' in 'struct std::enable_if<false`.

## Risks
- Because the file is compile or preprocess oriented, it checks interface shape and diagnostics more than deep runtime behavior.
- Expected-warning and expected-error tests are sensitive to wording and standard-mode drift, so harness failures can come from diagnostic changes as well as semantic regressions.

## Test/Build Signals
- Mode: `compile { target c++11` under c++11.
- Raw signals seen in the file: 0 `static_assert`, 0 `VERIFY`, 3 expected diagnostic markers.
- Declared test entry points or helpers: `inc`, `test01`, `test02`, `main`.
- Build surface: `functional`.
