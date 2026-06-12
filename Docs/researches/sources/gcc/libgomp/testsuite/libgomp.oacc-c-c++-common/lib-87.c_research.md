# Research: sources/gcc/libgomp/testsuite/libgomp.oacc-c-c++-common/lib-87.c

## Purpose
Exercises a focused slice of the OpenACC runtime library API and checks that libgomp accepts valid state transitions or reports the expected failure. It targets one narrow runtime behavior rather than a full algorithm, which makes the test useful as a regression guard for libgomp API semantics.

## Important APIs and Data Structures
OpenACC runtime calls `acc_get_current_cuda_context`, `acc_init`, `acc_shutdown`, `acc_get_num_devices`.

## Control Flow
Execution is centered in `main`, which performs setup, runs the operation under test, and validates the result before returning. The control path is a direct API scenario: select or allocate runtime resources, invoke one or more OpenACC library calls, and then check presence bits, copied values, pointer identity, or expected diagnostics. Validation is guarded with explicit `abort()` checks, which makes the test fail fast on the first mismatched runtime state or value.

## Dependencies
Direct includes: `<stdlib.h>`, `<unistd.h>`, `<openacc.h>`.

## Integration Points
The main integration point is the libgomp OpenACC runtime API surface, including device lifecycle, mapping tables, async queues, and memory-transfer primitives.

## Risks
The file is primarily a regression guard, so its main risk is silent behavioral drift in libgomp or GCC lowering that still compiles but changes runtime state or diagnostics.

## Test/Build Signals
Execution mode directives: `run`.
