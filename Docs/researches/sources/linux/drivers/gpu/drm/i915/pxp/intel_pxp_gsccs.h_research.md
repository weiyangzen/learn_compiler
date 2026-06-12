# Research: sources/linux/drivers/gpu/drm/i915/pxp/intel_pxp_gsccs.h

## Purpose
Declares the GSC-CS PXP backend interface and timeout constants.

## Important APIs/data structures
Defines `GSC_PENDING_RETRY_MAXCOUNT`, `GSC_PENDING_RETRY_PAUSE_MS`, and `GSCFW_MAX_ROUND_TRIP_LATENCY_MS`. Declares init/fini, session create, arb firmware session end, and readiness APIs, with stubs when PXP is disabled.

## Control flow
Compile-time conditionals select real declarations or no-op/false-returning stubs. Runtime control flow lives in `intel_pxp_gsccs.c`.

## Dependencies
Includes Linux types and GSC HECI submit timeout definitions.

## Integration points
Used by PXP core and session management to select the GSC-CS backend and compute backend wait time.

## Risks
Timeout constants directly affect user-visible readiness and termination waits. Stub behavior returns ready false when PXP is disabled.

## Test/build signals
Build config determines linkage. Runtime timeout behavior can be correlated with `GSCFW_MAX_ROUND_TRIP_LATENCY_MS`.
