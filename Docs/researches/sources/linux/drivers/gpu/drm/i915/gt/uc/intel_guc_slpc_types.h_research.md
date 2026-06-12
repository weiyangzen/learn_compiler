# Research: sources/linux/drivers/gpu/drm/i915/gt/uc/intel_guc_slpc_types.h

## Purpose
`intel_guc_slpc_types.h` defines the i915-owned SLPC state structure shared by SLPC implementation and callers.

## Important APIs/Data Structures
The main data structure is `struct intel_guc_slpc`. It contains the GuC-mapped shared-data VMA and CPU pointer, support/selection booleans, server min-frequency marker, platform min/RP0/RP1/boost frequencies, min/max softlimits, efficient-frequency override, power profile, media ratio mode, mutex, boost work, waiter count, and boost counter. It also defines `SLPC_RESET_TIMEOUT_MS`.

## Control Flow
The header has no executable flow. The fields support the implementation flow of allocation, enable/reset/query, sysfs frequency control, and waitboost work processing.

## Dependencies
It includes atomic, workqueue, mutex, and types headers. `struct i915_vma` and `struct slpc_shared_data` are used by pointer without being defined in this header, relying on includers for full definitions where needed.

## Integration Points
`struct intel_guc` embeds this state. `intel_guc_slpc.c`, debugfs, and frequency-management callers use the fields through APIs declared in `intel_guc_slpc.h`.

## Risks
The structure contains mutable cached policy state and synchronization primitives; direct field mutation outside the SLPC implementation can break locking and GuC/cache coherency assumptions.

## Test/Build Signals
Compilation validates field use by SLPC implementation and users. Runtime behavior is reflected by SLPC enable success, waitboost counts, and min/max softlimit state.
