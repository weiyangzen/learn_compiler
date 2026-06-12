# Research: sources/linux/drivers/gpu/drm/i915/display/intel_display_power_well.h

## Purpose

This header defines the display power-well descriptor model and declares the generic and platform-specific power-well APIs. It is the contract between topology tables, power-domain refcounting code, and hardware operation implementations.

## Important APIs/Data Structures

- `for_each_power_well()` and `for_each_power_well_reverse()` iterate the allocated power-well array in enable or disable order.
- `enum i915_power_well_id` assigns stable IDs to wells accessed directly outside normal domain iteration.
- `struct i915_power_well_instance` names a well, links it to a domain list, stores an optional unique ID, and carries platform-specific instance data for VLV, BXT, HSW, or Xe_LPD+ AUX.
- `struct i915_power_well_desc` points to an operation table and instance list and carries flags such as `always_on`, `fixed_enable_delay`, `has_fuses`, `is_tc_tbt`, IRQ pipe mask, and custom timeout.
- `struct i915_power_well` is the runtime object with descriptor pointer, domain bitmap, refcount, cached hardware state, and instance index.
- The header declares generic well lifecycle/query APIs plus platform operation-table externs.

## Control Flow

Topology code creates descriptors and instances, then allocates runtime `struct i915_power_well` entries. Power-domain code iterates those entries to acquire or release wells for a requested domain. Hardware implementation code uses the descriptor flags and instance union to run platform-specific sequences.

## Dependencies

The header includes Linux basic types, `intel_display_power.h` for domain masks and domain enum, and `intel_dpio_phy.h` for DPIO PHY/channel types. It forward-declares display, encoder, and operation-table structures.

## Integration Points

`intel_display_power_map.c` uses the descriptor and instance structs for platform tables. `intel_display_power.c` uses iteration, lookup, refcount, and state APIs. `intel_display_power_well.c` defines the operation tables declared here. Cherryview encoder/PHY paths consume the exported lane and channel power-gating helpers.

## Risks

The instance union must match the operation table that will consume it; using `.hsw.idx` with a non-HSW-style callback or omitting `.xelpdp.aux_ch` for an Xe_LPD+ AUX well would break hardware access. Explicit IDs must remain unique per platform. The reverse iterator assumes `power_well_count > 0` where used; callers with no display must avoid inappropriate iteration.

## Test/Build Signals

Compile-time signals include descriptor initializers using valid fields and all extern operation tables being defined. Runtime signals include correct well names and domains in power debug output, successful direct lookup for every ID used by platform init/suspend paths, and no refcount/hardware-state mismatch under runtime PM debug.
