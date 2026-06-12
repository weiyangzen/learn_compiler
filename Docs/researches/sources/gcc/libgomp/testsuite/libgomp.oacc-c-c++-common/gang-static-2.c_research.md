# Research: sources/gcc/libgomp/testsuite/libgomp.oacc-c-c++-common/gang-static-2.c

## Purpose
These tests validate `gang(static:...)` scheduling semantics and, in the second variant, expose the actual gang IDs used at runtime.

## Important APIs/Data Structures
Local functions: `test_static`, `test_nonstatic`, `main`. Key OpenACC directives here are `#pragma acc parallel loop gang (static:*) num_gangs (10)`, `#pragma acc parallel loop gang (static:1) num_gangs (10)`, `#pragma acc parallel loop gang (static:2) num_gangs (10)`, `#pragma acc parallel loop gang (static:5) num_gangs (10)`, `#pragma acc parallel loop gang (static:20) num_gangs (10)`, `#pragma acc parallel loop gang num_gangs (10)`, and 2 more. Runtime/library entry points referenced directly include `acc_on_device`, `acc_device_not_host`, `__builtin_goacc_parlevel_id`, `acc_device_host`. Direct includes in this file are `#include <assert.h>`, `#include <openacc.h>`, `#include <gomp-constants.h>`.

## Control Flow
`main` launches several gang-scheduled kernels and records either the current gang ID or a host fallback surrogate through the `GANG_ID` macro. Helper functions then verify whether consecutive elements share IDs in the pattern expected from static or non-static distribution.

## Dependencies
Compile-time dependencies are the listed headers `<assert.h>`, `<openacc.h>`, `<gomp-constants.h>`.

## Integration Points
It primarily integrates with the explicit `parallel` execution path and its associated data-clause lowering.

## Risks
This variant is sensitive to the runtime scheduler itself, not just parser acceptance. Variable expressions like `static:x` and `static:0+x` are included to catch late-folding mistakes.

## Test/Build Signals
A passing run means every assertion about per-element offsets or gang-ID grouping holds. `gang-static-2.c` intentionally exits early on host fallback because the scheduling shape is only meaningful on real accelerators. The main signal is successful compilation followed by completion without triggering the file's `abort`, `assert`, or `__builtin_abort` checks.
