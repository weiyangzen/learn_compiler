# Research: sources/linux/drivers/gpu/drm/i915/intel_uncore.h

## Purpose
Declares the i915 uncore abstraction for MMIO register access, forcewake domains, debug state, and helper APIs.

## Important APIs/data structures
Defines `enum forcewake_domain_id`, `enum forcewake_domains`, `struct intel_uncore_funcs`, `struct intel_forcewake_range`, and `struct intel_uncore`. Inline accessors provide raw reads/writes, traced dispatch reads/writes, RMW helpers, 64-bit 2x32 reads, and raw IRQ-oriented macros.

## Control flow
Normal `intel_uncore_read/write*()` calls dispatch through function pointers installed by `intel_uncore_init_mmio()`. Raw `_fw` accessors bypass dispatch and require callers to manage forcewake and locking explicitly. Wait helpers wrap register polling.

## Dependencies
Uses Linux spinlocks, notifiers, hrtimers, IO helpers, `i915_reg_defs.h`, and forward declarations for DRM, GT, and runtime PM structures.

## Integration points
Included by most i915 subsystems that touch MMIO, including PXP KCR accesses, GT forcewake handling, interrupt code, and debug paths.

## Risks
Raw accessors do not enforce forcewake or tracing and are only valid in carefully locked contexts. 64-bit MMIO write is intentionally not exposed through normal APIs due to ordering hazards on 32-bit systems.

## Test/build signals
Compile-time checks in the implementation validate domain bit layout. Runtime WARNs from forcewake and runtime PM assertions indicate misuse of the declared API.
