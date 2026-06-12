# Research: sources/gcc/libgomp/testsuite/libgomp.oacc-c-c++-common/unmap-infinity-1.c

## Purpose
Negative test that ensures `acc_unmap_data` refuses to unmap a variable that is device-resident through `#pragma acc declare device_resident` rather than through `acc_map_data`.

## Important APIs/Data Structures
Declares a global `int foo[16]` with `#pragma acc declare device_resident(foo)`, then calls `acc_init` and `acc_unmap_data`. The data structure under test is the runtime's host-to-device mapping record for a declared global.

## Control Flow
`main` initializes the default accelerator, calls `acc_unmap_data((void *) foo)`, and returns. The testsuite expects that call to emit a specific libgomp diagnostic and fail rather than succeed silently.

## Dependencies
Depends on `<openacc.h>`, OpenACC declare support, and a runtime configuration where explicit mappings are distinct from shared memory; hence the skip when `ACC_MEM_SHARED=0` is absent.

## Integration Points
Exercises libgomp's mapping-table validation for API misuse. It specifically distinguishes user-created `acc_map_data` entries from compiler-managed declare mappings.

## Risks
The expected output string is tightly coupled to libgomp diagnostics and can break on wording changes. It also covers only one misuse path, not broader unmap error handling.

## Test/Build Signals
The file uses `dg-output` to match the runtime error text and `dg-shouldfail` to require non-successful execution. The absence of that failure is itself a regression.
