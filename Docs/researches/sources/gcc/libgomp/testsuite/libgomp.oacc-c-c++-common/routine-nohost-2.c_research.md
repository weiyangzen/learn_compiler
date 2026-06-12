# Research: sources/gcc/libgomp/testsuite/libgomp.oacc-c-c++-common/routine-nohost-2.c

## Purpose
Standalone OpenACC runtime/compiler test. It checks `#pragma acc routine` lowering, callability on the device, and clause-specific behavior such as gang/worker/vector/nohost handling. Runtime API calls are part of the observed surface, so both compiler lowering and libgomp/OpenACC library state matter.

## Important APIs/Data Structures
- OpenACC directive sites: `#pragma acc routine //nohost`, `#pragma acc serial copy(x)`.
- Runtime/API symbols: `acc_device_host`, `acc_get_device_type`.
- Defined entry points/helpers: `main`.
- Important state/macros: `int x = -10;`.

## Control Flow
The translation unit is executable and centers on `main`. It contains 2 OpenACC pragma site(s), 0 loop construct(s), and 2 explicit assertion/abort check(s).

## Dependencies
- System headers: `<assert.h>`, `<openacc.h>`.

## Integration Points
- OpenACC directive integration: `routine`, `serial`.
- OpenACC runtime integration: `acc_device_host`, `acc_get_device_type`.
- Harness integration: `{ dg-additional-sources routine-nohost-2_2.c }`; `{ dg-additional-options "-fno-inline" } for stable results regarding OpenACC 'routine'.`.

## Risks
- The behavior is target-sensitive and already guarded by skip/runtime-device logic; host fallback, shared-memory mode, or accelerator selection can change the observed path.
- Weak/nohost routing depends on linker behavior and offload routine registration; target differences can flip whether a symbol is callable on the device.

## Test/Build Signals
- `{ dg-require-effective-target weak_undefined }`
- `{ dg-additional-sources routine-nohost-2_2.c }`
- `{ dg-additional-options "-fno-inline" } for stable results regarding OpenACC 'routine'.`
- `{ dg-add-options weak_undefined }`
- `{ dg-warning {using .vector_length \(32\)., ignoring 1} "" { target openacc_nvidia_accel_selected } .-1 }`
- Static signal summary: 1 function definition(s), 2 OpenACC pragma site(s), 2 explicit assertion/abort check(s).
