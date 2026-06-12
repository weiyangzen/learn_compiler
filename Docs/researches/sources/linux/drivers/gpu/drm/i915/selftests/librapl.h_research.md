# Research: sources/linux/drivers/gpu/drm/i915/selftests/librapl.h

## Purpose
This header declares the small RAPL interface used by i915 selftests to determine whether energy measurement is available and to read energy in microjoules.

## Important APIs/data structures
It forward-declares `struct drm_i915_private` and exposes `librapl_supported()` plus `librapl_energy_uJ()`. No state objects are declared.

## Control flow
Expected use is a capability check followed by optional energy reads around a measured workload. The implementation in the paired source currently makes the capability check fail.

## Dependencies
The header depends only on Linux integer and boolean types from `<linux/types.h>`.

## Integration points
Selftests can include this header without pulling in wider i915 internals, then pass the driver private object when testing support.

## Risks
The API does not encode sampling validity or units beyond the function name. Callers must handle unsupported platforms explicitly.

## Test/build signals
Compilation of RAPL-aware selftests validates the contract. Runtime signal is whether tests skip gracefully when support is false.
