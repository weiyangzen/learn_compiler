# Research: sources/gcc/libgomp/testsuite/libgomp.oacc-c-c++-common/lib-65.c

## Purpose
Exercises a focused slice of the OpenACC runtime library API and checks that libgomp accepts valid state transitions or reports the expected failure. It targets one narrow runtime behavior rather than a full algorithm, which makes the test useful as a regression guard for libgomp API semantics.

## Important APIs and Data Structures
OpenACC runtime calls `acc_malloc`, `acc_memcpy_to_device`, `acc_memcpy_from_device`, `acc_free`.

## Control Flow
Execution is centered in `main`, which performs setup, runs the operation under test, and validates the result before returning. The control path is a direct API scenario: select or allocate runtime resources, invoke one or more OpenACC library calls, and then check presence bits, copied values, pointer identity, or expected diagnostics. Validation is guarded with explicit `abort()` checks, which makes the test fail fast on the first mismatched runtime state or value.

## Dependencies
Direct includes: `<stdio.h>`, `<string.h>`, `<stdlib.h>`, `<openacc.h>`.

## Integration Points
The main integration point is the libgomp OpenACC runtime API surface, including device lifecycle, mapping tables, async queues, and memory-transfer primitives. Radeon/GCN special cases acknowledge backend-specific worker or vector limitations.

## Risks
The file intentionally drives error paths, so a runtime that silently accepts invalid inputs would break the diagnostics contract even if the operational path still runs.

## Test/Build Signals
The source contains `dg-skip-if` guards, so target capabilities and `ACC_MEM_SHARED` configuration are part of the intended contract. Expected output or diagnostic fragments include `CheCKpOInT(\n|\r\n|\r).*`; `invalid host or device address`.
