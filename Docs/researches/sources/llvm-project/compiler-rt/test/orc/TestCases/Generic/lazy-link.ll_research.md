# Research: sources/llvm-project/compiler-rt/test/orc/TestCases/Generic/lazy-link.ll

## Purpose
This file is a ORC LLVM IR input/test for Generic. It provides small IR modules for lazy linking, symbol visibility, or initialization flows under ORC JITLink. Source comments note: Check that files passed with the -lazy option aren't linked unless they're needed. The foo-ret-42.ll file, which contains only code, should not be

## Important APIs/data structures
defines or references key symbols `foo`, `x`, `bar`, `baz`, `main`; declares IR globals/functions `@foo`, `@x`, `@bar`, `@baz`, `@main`.
High-signal call sites or macros include `foo`, `bar`, `baz`, `linked`, `main`.

## Control flow
Lit first builds or links the IR according to RUN lines, then FileCheck or process exit status validates the resulting JIT/runtime behavior.

## Dependencies
Depends on `%clang`, `%llvm_jitlink`, `FileCheck`, `not`, `%ar`.

## Integration points
Integrates with ORC through llvm-jitlink or lli ORC JITLink invocations and the compiler-rt ORC runtime archive selected by `test/orc/lit.cfg.py`.

## Risks
platform or feature gating must stay synchronized with actual runtime support; diagnostic or output wording changes can make checks brittle.

## Test/build signals
9 RUN command(s), 1 REQUIRES marker(s), 1 UNSUPPORTED marker(s). Representative RUN command: `rm -rf %t && mkdir -p %t` Additional RUN lines cover 8 further compile/link/run step(s). Required features: `target={{(arm|aarch|x86_)64.*}}`. Unsupported markers: `system-windows`. Uses FileCheck prefixes `CHECK`, `CHECK-DAG`, `CHECK-NOT`. Representative expectations mention `Linking {{.*}}main.o`; `Linking <indirect stubs graph #1>`; `Linking {{.*}}x.o`.
