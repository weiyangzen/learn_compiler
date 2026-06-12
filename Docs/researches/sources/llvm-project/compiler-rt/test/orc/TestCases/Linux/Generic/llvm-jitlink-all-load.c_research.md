# Research: sources/llvm-project/compiler-rt/test/orc/TestCases/Linux/Generic/llvm-jitlink-all-load.c

## Purpose
This file is a ORC runtime regression input for Linux. It provides a focused object, source, or IR scenario used by llvm-jitlink/lli ORC runtime tests. Source comments note: Check that the -all_load flag to llvm-jitlink causes all objects from archives to be loaded, regardless of whether or not they're referenced.

## Important APIs/data structures
defines or references key symbols `main`.
High-signal call sites or macros include `main`.

## Control flow
Runtime control starts in `main`, executes a compact scenario and returns success or failure.

## Dependencies
Depends on `%clangxx`, `%clang`, `%llvm_jitlink`, `not`.

## Integration points
Integrates with ORC through llvm-jitlink or lli ORC JITLink invocations and the compiler-rt ORC runtime archive selected by `test/orc/lit.cfg.py`.

## Risks
platform or feature gating must stay synchronized with actual runtime support.

## Test/build signals
5 RUN command(s), 1 REQUIRES marker(s). Representative RUN command: `rm -rf %t && mkdir -p %t` Additional RUN lines cover 4 further compile/link/run step(s). Required features: `system-darwin && host-arch-compatible`. No FileCheck patterns are embedded in this file.
