# Research: sources/gcc/libgomp/testsuite/libgomp.oacc-c-c++-common/routine-nohost-1.c

## Purpose
Standalone OpenACC runtime/compiler test. It checks `#pragma acc routine` lowering, callability on the device, and clause-specific behavior such as gang/worker/vector/nohost handling. Runtime API calls are part of the observed surface, so both compiler lowering and libgomp/OpenACC library state matter.

## Important APIs/Data Structures
- OpenACC directive sites: `#pragma acc routine`, `#pragma acc routine nohost`, `#pragma acc parallel loop copyout(x)`.
- Runtime/API symbols: `acc_device_`, `acc_device_host`, `acc_device_not_host`, `acc_get_device_type`, `acc_on_device`.
- Defined entry points/helpers: `fact`, `fact_nohost`, `main`.
- Important state/macros: `#define N 10`; `int x[N];`.

## Control Flow
The translation unit is executable and centers on `main`. It contains 3 OpenACC pragma site(s), 2 loop construct(s), and 2 explicit assertion/abort check(s). Helper routines `fact`, `fact_nohost` prepare the state that `main` drives and validates.

## Dependencies
- System headers: `<assert.h>`, `<openacc.h>`.

## Integration Points
- OpenACC directive integration: `routine`, `parallel`.
- OpenACC runtime integration: `acc_device_`, `acc_device_host`, `acc_device_not_host`, `acc_get_device_type`, `acc_on_device`.
- Harness integration: `{ dg-skip-if "TODO PR82391" { *-*-* } { "-O0" } }`; `{ dg-additional-options "-fdump-tree-oaccloops" }`; `{ dg-additional-options "-fno-inline" } for stable results regarding OpenACC 'routine'.`; `{ dg-final { scan-tree-dump-times {(?n)^OpenACC routine 'fact_nohost' has 'nohost' clause\.$} 1 oaccloops { target c } } }`; ... .

## Risks
- The behavior is target-sensitive and already guarded by skip/runtime-device logic; host fallback, shared-memory mode, or accelerator selection can change the observed path.
- Weak/nohost routing depends on linker behavior and offload routine registration; target differences can flip whether a symbol is callable on the device.

## Test/Build Signals
- `{ dg-skip-if "TODO PR82391" { *-*-* } { "-O0" } }`
- `{ dg-additional-options "-fdump-tree-oaccloops" }`
- `{ dg-additional-options "-fno-inline" } for stable results regarding OpenACC 'routine'.`
- `{ dg-final { scan-tree-dump-times {(?n)^OpenACC routine 'fact_nohost' has 'nohost' clause\.$} 1 oaccloops { target c } } }`
- `{ dg-final { scan-tree-dump-times {(?n)^OpenACC routine 'int fact_nohost\(int\)' has 'nohost' clause\.$} 1 oaccloops { target { c++ && { ! offloading_enabled } } } } }`
- `{ dg-final { scan-tree-dump-times {(?n)^OpenACC routine 'fact_nohost\(int\)' has 'nohost' clause\.$} 1 oaccloops { target { c++ && offloading_enabled } } } }`
- Static signal summary: 3 function definition(s), 3 OpenACC pragma site(s), 2 explicit assertion/abort check(s).
