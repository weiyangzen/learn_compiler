# Research: sources/linux/include/drm/intel/i915_pxp_tee_interface.h

## Purpose
Declares the protected Xe Path (PXP) component interface between i915 and a TEE/GSC service provider.

## Important APIs/Data Structures
`struct i915_pxp_component_ops` provides `send`, `recv`, and `gsc_command` callbacks plus module ownership. `struct i915_pxp_component` stores the TEE device, ops pointer, and mutex protecting those members.

## Control Flow
The consumer sends PXP messages with timeouts, receives replies with timeouts, or issues scatterlist-based GSC commands identified by client and fence IDs. The mutex guards provider replacement or teardown.

## Dependencies
Depends on Linux device and mutex types plus a forward declaration for `struct scatterlist`.

## Integration Points
Integrates i915 protected-content code with a TEE bus provider and newer GSC command path without exposing the provider implementation.

## Risks
Timeout handling and scatterlist length correctness are critical. Provider lifetime must be protected by the mutex, and callers must distinguish transport errors from protocol-level failures.

## Test/Build Signals
Build signals are callback prototype matches. Runtime signals are successful component binding, command byte counts, timeout behavior, and protected-content session setup using the provider.
