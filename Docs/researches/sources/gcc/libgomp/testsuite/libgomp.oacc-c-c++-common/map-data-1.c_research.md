# Research: sources/gcc/libgomp/testsuite/libgomp.oacc-c-c++-common/map-data-1.c

## Purpose
Verify that 'acc_map_data' does not copy data to, and 'acc_unmap_data' does not copy data from the device. The mapping logic under test is observable only indirectly, so the file uses copied-back values or pointer-translation queries as evidence of correct mapping-table state.

## Important APIs and Data Structures
OpenACC runtime calls `acc_malloc`, `acc_memcpy_to_device`, `acc_map_data`, `acc_memcpy_from_device`, `acc_unmap_data`, `acc_free`.

## Control Flow
Execution is centered in `main`, which performs setup, runs the operation under test, and validates the result before returning. The test stresses mapping state either by binding host pointers to explicit device allocations or by repeatedly constructing mapped launch arguments, then checks copied values or pointer translation. Validation is guarded with explicit `abort()` checks, which makes the test fail fast on the first mismatched runtime state or value.

## Dependencies
Direct includes: `<stdlib.h>`, `<string.h>`, `<openacc.h>`.

## Integration Points
The file targets libgomp mapping-table behavior, either for explicit host/device associations or for launch-argument packing under many mapped variables. Conditional checks gated by `ACC_MEM_SHARED` mean the same source intentionally accepts different pointer identities or presence semantics on shared-memory versus discrete-memory targets.

## Risks
Mapping-table corruption would surface as wrong pointer translation, overlapping ranges, or copied values changing when mapping and unmapping are supposed to be metadata-only.

## Test/Build Signals
The source contains `dg-skip-if` guards, so target capabilities and `ACC_MEM_SHARED` configuration are part of the intended contract.
