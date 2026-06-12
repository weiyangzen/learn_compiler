# Research: sources/gcc/libgomp/testsuite/libgomp.c-c++-common/metadirective-1.c

## Purpose
This file exercises metadirective resolution by target device, construct, or implementation traits in GCC's `libgomp.c-c++-common` testsuite. The active OpenMP surface is metadirective, teams, target, loop, and the validation style is return-code based validation. Operationally, the test prepares scalar or array state, selects code paths through compiler or runtime variant resolution, enters at least one target/offload region, and distributes work across OpenMP execution agents, and then checks that the observed result matches the expected host-side semantics.

## Important APIs/Data Structures
Defined entry points include `f` and `main`. Directive coverage centers on `metadirective`, `teams`, `target`, and `loop`. Preprocessor hooks that shape the generated test include `N`.

## Control Flow
Execution starts in `main` It prepares scalar or array state, then selects code paths through compiler or runtime variant resolution, enters at least one target/offload region, and distributes work across OpenMP execution agents through metadirective, teams, target, loop. The final phase uses return-code based validation to terminate on the first semantic mismatch.

## Dependencies
.

## Integration Points
Testsuite metadata includes `dg-do run { target { ! offload_target_nvptx`, `dg-do compile { target offload_target_nvptx`, `dg-additional-options "-Wno-deprecated-openmp"`, and `dg-bogus "'target' construct with nested 'teams' construct contains directives outside of the 'teams' construct" "PR118694" { xfail offload_target_nvptx`. Integration points for the compiler/runtime path are libgomp target runtime and offload plugin hooks. Because this lives in the common libgomp testsuite directory, it is meant to behave consistently across host builds and any enabled offload targets that satisfy the embedded test guards.

## Risks
Metadirective resolution is highly context-sensitive; backend trait support, host fallback, and nesting legality all affect which directive the compiler materializes. It also carries `PR118694` as explicit bug provenance.

## Test/Build Signals
The primary signal is successful execution under the libgomp testsuite, clean compilation without needing execution, return-code based validation, and the extra front-end options embedded in the test metadata. File-local evidence comes from return-code based validation, while the surrounding harness interprets dg-do run { target { ! offload_target_nvptx, dg-do compile { target offload_target_nvptx, dg-additional-options "-Wno-deprecated-openmp", dg-bogus "'target' construct with nested 'teams' construct contains directives outside of the 'teams' construct" "PR118694" { xfail offload_target_nvptx to decide whether the case should run, only link, or only compile.
