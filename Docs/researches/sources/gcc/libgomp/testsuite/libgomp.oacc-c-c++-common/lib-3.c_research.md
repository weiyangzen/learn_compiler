# Research: sources/gcc/libgomp/testsuite/libgomp.oacc-c-c++-common/lib-3.c

## Purpose
Expect an error message when shutting down a device different from the one that has been initialized. It targets one narrow runtime behavior rather than a full algorithm, which makes the test useful as a regression guard for libgomp API semantics.

## Important APIs and Data Structures
OpenACC runtime calls `acc_init`, `acc_shutdown`.

## Control Flow
Execution is centered in `main`, which performs setup, runs the operation under test, and validates the result before returning. The control path is a direct API scenario: select or allocate runtime resources, invoke one or more OpenACC library calls, and then check presence bits, copied values, pointer identity, or expected diagnostics.

## Dependencies
Direct includes: `<stdio.h>`, `<openacc.h>`.

## Integration Points
The main integration point is the libgomp OpenACC runtime API surface, including device lifecycle, mapping tables, async queues, and memory-transfer primitives.

## Risks
The file intentionally drives error paths, so a runtime that silently accepts invalid inputs would break the diagnostics contract even if the operational path still runs.

## Test/Build Signals
Execution mode directives: `run { target { ! openacc_host_selected }`. Expected output or diagnostic fragments include `CheCKpOInT(\n|\r\n|\r).*`; `no device initialized`.
