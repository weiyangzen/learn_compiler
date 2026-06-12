# Research: sources/gcc/libgomp/testsuite/libgomp.c-c++-common/declare-target-indirect-2.c

## Purpose
This file exercises device-callable indirect function dispatch through declare-target symbols in GCC's `libgomp.c-c++-common` testsuite. The active OpenMP surface is begin/end declare target indirect, declare target indirect, declare target, target teams distribute parallel for, teams distribute parallel for, distribute parallel for, and 4 more, and the validation style is return-code based validation. Operationally, the test prepares scalar or array state, enters at least one target/offload region and distributes work across OpenMP execution agents, and then checks that the observed result matches the expected host-side semantics.

## Important APIs/Data Structures
Defined entry points include `foo`, `bar`, `baz`, and `main`. Directive coverage centers on `begin/end declare target indirect`, `declare target indirect`, `declare target`, `target teams distribute parallel for`, `teams distribute parallel for`, `distribute parallel for`, `parallel for`, and `teams`. Preprocessor hooks that shape the generated test include `N`.

## Control Flow
Execution starts in `main` It prepares scalar or array state, then enters at least one target/offload region and distributes work across OpenMP execution agents through begin/end declare target indirect, declare target indirect, declare target, target teams distribute parallel for, teams distribute parallel for, distribute parallel for, and 4 more. The final phase uses return-code based validation to terminate on the first semantic mismatch.

## Dependencies
.

## Integration Points
Testsuite metadata includes `dg-do run`. Integration points for the compiler/runtime path are libgomp target runtime and offload plugin hooks. Because this lives in the common libgomp testsuite directory, it is meant to behave consistently across host builds and any enabled offload targets that satisfy the embedded test guards.

## Risks
The fragile point is function-pointer identity across host and device images; wrong lowering can compile cleanly but call the wrong entry point or fail to map the pointer value.

## Test/Build Signals
The primary signal is successful execution under the libgomp testsuite and return-code based validation. File-local evidence comes from return-code based validation, while the surrounding harness interprets dg-do run to decide whether the case should run, only link, or only compile.
