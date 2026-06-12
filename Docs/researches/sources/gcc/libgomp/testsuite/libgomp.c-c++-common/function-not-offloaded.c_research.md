# Research: sources/gcc/libgomp/testsuite/libgomp.c-c++-common/function-not-offloaded.c

## Purpose
This file exercises negative offload coverage where required device symbols are intentionally unavailable in GCC's `libgomp.c-c++-common` testsuite. The active OpenMP surface is declare target, target, and the validation style is return-code based validation. Operationally, the test prepares scalar or array state, enters at least one target/offload region, and then checks that the observed result matches the expected host-side semantics.

## Important APIs/Data Structures
Defined entry points include `main`. Directive coverage centers on `declare target` and `target`.

## Control Flow
Execution starts in `main` It prepares scalar or array state, then enters at least one target/offload region through declare target, target. The final phase uses return-code based validation to terminate on the first semantic mismatch.

## Dependencies
Testsuite metadata pulls in extra sources `sources/gcc/libgomp/testsuite/libgomp.c-c++-common/function-not-offloaded-aux.c`. Externally declared symbols include `foo`.

## Integration Points
Testsuite metadata includes `dg-do link`, `dg-excess-errors "unresolved symbol foo, lto1, mkoffload and lto-wrapper fatal errors" { target { offload_target_nvptx || offload_target_amdgcn`, `dg-additional-sources "function-not-offloaded-aux.c"`, and `dg-additional-options "-Wno-deprecated-openmp"`. Integration points for the compiler/runtime path are additional translation units `sources/gcc/libgomp/testsuite/libgomp.c-c++-common/function-not-offloaded-aux.c` and libgomp target runtime and offload plugin hooks. Because this lives in the common libgomp testsuite directory, it is meant to behave consistently across host builds and any enabled offload targets that satisfy the embedded test guards.

## Risks
Negative offload tests can fail spuriously if the toolchain starts resolving the symbol or if diagnostics change shape without changing semantics.

## Test/Build Signals
The primary signal is successful host/offload link composition, return-code based validation, and the extra front-end options embedded in the test metadata. File-local evidence comes from return-code based validation, while the surrounding harness interprets dg-do link, dg-excess-errors "unresolved symbol foo, lto1, mkoffload and lto-wrapper fatal errors" { target { offload_target_nvptx || offload_target_amdgcn, dg-additional-sources "function-not-offloaded-aux.c", dg-additional-options "-Wno-deprecated-openmp" to decide whether the case should run, only link, or only compile.
