# Research: sources/linux/drivers/gpu/drm/i915/pxp/intel_pxp_cmd.c

## Purpose
Builds and submits GPU command sequences used to terminate a protected content session through the PXP VCS context.

## Important APIs/data structures
Public API is `intel_pxp_terminate_session()`. Static emitters produce session selection, inline termination, and wait commands using `MFX_WAIT`, `MI_FLUSH_DW`, `MI_SET_APPID`, and `CRYPTO_KEY_EXCHANGE`.

## Control flow
Termination creates an `i915_request` on `pxp->ce`, optionally emits the engine init breadcrumb, reserves ring space, writes selection plus termination plus wait commands, commits at max priority, waits up to `HZ / 5`, and returns command or timeout errors.

## Dependencies
Depends on Intel context/request/ring APIs, GPU command definitions, scheduler priority, request tracing, and PXP enable checks.

## Integration points
Called by `intel_pxp_session.c` during arb-session/global teardown before KCR global terminate and firmware stream-key invalidation.

## Risks
Ring length constants must match emitted dwords. Request commit manually handles timeline mutex unpinning and queueing, so ordering must match request lifecycle rules. Timeout leaves PXP inactive until later recovery.

## Test/build signals
Failures surface as returned `PTR_ERR`, command emit errors, request errors, or `-ETIME` from request wait. Trace event `i915_request_add` records submitted termination requests.
