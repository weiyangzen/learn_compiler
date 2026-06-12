# Research: sources/gcc/libgomp/testsuite/libgomp.oacc-c-c++-common/subr.h

## Purpose
Provides small device-callable delay helpers for OpenACC tests, mainly to create timing gaps or enforce ordering in kernels on NVIDIA targets.

## Important APIs/Data Structures
Defines a `nohost` OpenACC routine `clock()` guarded by `ACC_DEVICE_TYPE_nvidia`, implemented with inline PTX `mov.u32 %clock`. Exposes `delay` and `delay2`, both spin-wait helpers over an `unsigned long` delay count; `delay2` also stores a thread identifier into an output slot.

## Control Flow
`clock()` reads the hardware counter, `delay()` loops until elapsed ticks exceed the requested threshold, and `delay2()` does the same before publishing `tid` into `d_o[0]`. There is no host-specific branch beyond the NVIDIA preprocessor guard.

## Dependencies
Depends on OpenACC routine semantics, target macro selection, and NVIDIA PTX support. The header assumes inclusion into translation units that are compiled for device code.

## Integration Points
Designed for inclusion by other libgomp tests that need deterministic-ish on-device waiting without pulling in a larger timing utility. `delay2` doubles as a synchronization observation point because it writes a result after the wait.

## Risks
The helper is target-specific and will not build meaningfully on non-NVIDIA accelerators if the guard is bypassed. Busy-waiting on the device can magnify timing nondeterminism or trigger watchdog limits in constrained environments.

## Test/Build Signals
There are no direct `dg-*` directives in the header. Build success depends on the including test selecting an NVIDIA OpenACC target where `#pragma acc routine nohost` and inline PTX are accepted.
