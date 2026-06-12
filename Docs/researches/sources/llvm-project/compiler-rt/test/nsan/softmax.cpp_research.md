# Research: sources/llvm-project/compiler-rt/test/nsan/softmax.cpp

## Purpose
This file is a NumericalStabilitySanitizer softmax regression. It compares an intentionally unstable exponential normalization with a max-shifted stable implementation to ensure NSan reports NaN/instability only for the unsafe path. Source comments note: include<iostream> include<vector>

## Important APIs/data structures
defines or references key symbols `__attribute__`, `main`.
High-signal call sites or macros include `exp`, `std::exp`, `max`, `softmax`, `stable_softmax`, `std::max_element`, `begin`, `end`, `main`, `SOFTMAX`.

## Control flow
Runtime control starts in `main`, prints or returns data checked by FileCheck.

## Dependencies
Depends on `%clangxx_nsan`, `%clangxx`, `%clang`, `FileCheck`, `env`, `%run`, `NSAN_OPTIONS`.

## Integration points
Integrates with the NSan lit substitutions (`%clangxx_nsan`, `%run`) and sanitizer runtime diagnostics, usually asserting warning text with FileCheck or a clean process exit for stable algorithms.

## Risks
diagnostic or output wording changes can make checks brittle; sanitizer thresholds/options can hide or expose numerical warnings.

## Test/build signals
8 RUN command(s). Representative RUN command: `%clangxx_nsan -O0 -g -DSOFTMAX=softmax %s -o %t` Additional RUN lines cover 7 further compile/link/run step(s). Uses FileCheck prefixes `CHECK`. Representative expectations mention `WARNING: NumericalStabilitySanitizer: NaN detected`.
