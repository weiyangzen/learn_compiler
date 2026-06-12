# Research: sources/gcc/libgomp/testsuite/libgomp.oacc-c-c++-common/reduction-7.c

## Purpose
Standalone OpenACC runtime/compiler test. It validates reduction lowering and result merging across OpenACC `parallel`, `loop`, gang/worker/vector, or scalar operator variants. Most of the observable behavior is driven by OpenACC directives embedded directly in the translation unit.

## Important APIs/Data Structures
- OpenACC directive sites: `#pragma acc parallel num_gangs(32) num_workers(32) vector_length(32)`, `#pragma acc loop gang reduction(+:res)`, `#pragma acc loop gang reduction(*:res)`, `#pragma acc loop gang vector reduction(+:res)`, ... .
- Defined entry points/helpers: `g_np_1`, `gv_np_1`, `gw_np_1`, `gwv_np_1`, `gwv_np_2`, `gwv_np_3`, `gwv_np_4`, `v_p_1`, ... .
- Important state/macros: `int i, arr[1024], res = 0, hres = 0;`; `arr[i] = i;`; `res += arr[i];`; `hres += arr[i];`; ... .

## Control Flow
The translation unit is executable and centers on `main`. It contains 17 OpenACC pragma site(s), 61 loop construct(s), and 17 explicit assertion/abort check(s). Helper routines `g_np_1`, `gv_np_1`, `gw_np_1`, `gwv_np_1`, `gwv_np_2`, `gwv_np_3`, ... prepare the state that `main` drives and validates.

## Dependencies
- System headers: `<assert.h>`.

## Integration Points
- OpenACC directive integration: `parallel`, `loop`.
- Harness integration: `{ dg-additional-options "-Wopenacc-parallelism" } for testing/documenting`.

## Risks
- Floating-point or complex-value checks rely on exact results in several cases, so backend reduction order or math-mode changes can surface as hard test failures.

## Test/Build Signals
- `{ dg-additional-options "-Wopenacc-parallelism" } for testing/documenting`
- `{ dg-warning "region is worker partitioned but does not contain worker partitioned code" "" { target *-*-* } .-1 }`
- `{ dg-warning "region is vector partitioned but does not contain vector partitioned code" "" { target *-*-* } .-2 }`
- `{ dg-warning "region is worker partitioned but does not contain worker partitioned code" "" { target *-*-* } .-1 }`
- `{ dg-warning "region is vector partitioned but does not contain vector partitioned code" "" { target *-*-* } .-2 }`
- `{ dg-warning "region is worker partitioned but does not contain worker partitioned code" "" { target *-*-* } .-1 }`
- Additional DejaGNU directives are present beyond the first 6, mainly refining build options or expected diagnostics.
- Static signal summary: 14 function definition(s), 17 OpenACC pragma site(s), 17 explicit assertion/abort check(s).
