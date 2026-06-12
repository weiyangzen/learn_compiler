# Research: sources/gcc/libgomp/testsuite/libgomp.oacc-c-c++-common/par-reduction-2.c

## Purpose
Standalone OpenACC runtime/compiler test. It validates reduction lowering and result merging across OpenACC `parallel`, `loop`, gang/worker/vector, or scalar operator variants. Runtime API calls are part of the observed surface, so both compiler lowering and libgomp/OpenACC library state matter.

## Important APIs/Data Structures
- OpenACC directive sites: `#pragma acc parallel num_gangs(GANGS) num_workers(32) vector_length(32) \`, `#pragma acc atomic`.
- Runtime/API symbols: `acc_async_wait`, `acc_async_wait_all`.
- Defined entry points/helpers: `main`.
- Important state/macros: `int res, res1 = 0, res2 = 0;`; `res = GANGS * 5;`; `res1 *= 5;`; `res2 *= 5;`; ... .

## Control Flow
The translation unit is executable and centers on `main`. It contains 2 OpenACC pragma site(s), 1 loop construct(s), and 4 explicit assertion/abort check(s).

## Dependencies
- System headers: `<assert.h>`, `<openacc.h>`.

## Integration Points
- OpenACC directive integration: `parallel`, `atomic`.
- OpenACC runtime integration: `acc_async_wait`, `acc_async_wait_all`.
- Harness integration: `{ dg-additional-options "-Wopenacc-parallelism" } for testing/documenting`.

## Risks
- The test is deliberately binary: any mismatch reaches `assert`, `abort`, or a missing expected diagnostic, so small semantic shifts become immediate regressions.

## Test/Build Signals
- `{ dg-additional-options "-Wopenacc-parallelism" } for testing/documenting`
- `{ dg-bogus "warning: region is gang partitioned but does not contain gang partitioned code" "TODO 'reduction', 'atomic'" { xfail { ! openacc_host_selected } } .-2 }`
- `{ dg-warning "region is worker partitioned but does not contain worker partitioned code" "" { target *-*-* } .-3 }`
- `{ dg-warning "region is vector partitioned but does not contain vector partitioned code" "" { target *-*-* } .-4 }`
- `{ dg-bogus "warning: region is gang partitioned but does not contain gang partitioned code" "TODO 'reduction', 'atomic'" { xfail { ! openacc_host_selected } } .-2 }`
- `{ dg-warning "region is worker partitioned but does not contain worker partitioned code" "" { target *-*-* } .-3 }`
- Additional DejaGNU directives are present beyond the first 6, mainly refining build options or expected diagnostics.
- Static signal summary: 1 function definition(s), 2 OpenACC pragma site(s), 4 explicit assertion/abort check(s).
