# Research: sources/gcc/libgomp/testsuite/libgomp.c-c++-common/function-not-offloaded-aux.c

## Purpose
This file exercises negative offload coverage where required device symbols are intentionally unavailable in GCC's `libgomp.c-c++-common` testsuite. The active OpenMP surface is declare target, target, and the validation style is return-code based validation. Operationally, the test prepares scalar or array state, enters at least one target/offload region, and then checks that the observed result matches the expected host-side semantics.

## Important APIs/Data Structures
Defined entry points include `__attribute__`. Directive coverage centers on `declare target` and `target`.

## Control Flow
Top-level execution is driven by `__attribute__` It prepares scalar or array state, then enters at least one target/offload region through declare target, target. The final phase uses return-code based validation to terminate on the first semantic mismatch.

## Dependencies
Externally declared symbols include `var`.

## Integration Points
Testsuite metadata includes `dg-skip-if "" { *-*-*`. Integration points for the compiler/runtime path are libgomp target runtime and offload plugin hooks. Because this lives in the common libgomp testsuite directory, it is meant to behave consistently across host builds and any enabled offload targets that satisfy the embedded test guards.

## Risks
Negative offload tests can fail spuriously if the toolchain starts resolving the symbol or if diagnostics change shape without changing semantics.

## Test/Build Signals
The primary signal is return-code based validation. File-local evidence comes from return-code based validation, while the surrounding harness interprets dg-skip-if "" { *-*-* to decide whether the case should run, only link, or only compile.
