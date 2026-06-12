# Research: sources/llvm-project/compiler-rt/test/nsan/vec_sqrt_ext.cpp

## Purpose
This file is a NumericalStabilitySanitizer vector math regression. It drives vector square-root operations on negative lanes to verify NaN detection across optimization levels and vector lowering paths. Source comments note: include <iostream> include <cmath>

## Important APIs/data structures
includes `<iostream>`, `<cmath>`; defines or references key symbols `__attribute__`, `simd_sqrt`, `main`.
High-signal call sites or macros include `simd_sqrt`, `vector_size`, `__builtin_elementwise_sqrt`, `main`.

## Control flow
Runtime control starts in `main`, prints or returns data checked by FileCheck.

## Dependencies
Depends on `%clangxx_nsan`, `%clangxx`, `%clang`, `FileCheck`, `env`, `%run`, `NSAN_OPTIONS`, `<iostream>`, `<cmath>`.

## Integration points
Integrates with the NSan lit substitutions (`%clangxx_nsan`, `%run`) and sanitizer runtime diagnostics, usually asserting warning text with FileCheck or a clean process exit for stable algorithms.

## Risks
diagnostic or output wording changes can make checks brittle; sanitizer thresholds/options can hide or expose numerical warnings.

## Test/build signals
4 RUN command(s). Representative RUN command: `%clangxx_nsan -O0 -g -mavx %s -o %t` Additional RUN lines cover 3 further compile/link/run step(s). Uses FileCheck prefixes `CHECK`. Representative expectations mention `WARNING: NumericalStabilitySanitizer: NaN detected`; `WARNING: NumericalStabilitySanitizer: NaN detected`.
