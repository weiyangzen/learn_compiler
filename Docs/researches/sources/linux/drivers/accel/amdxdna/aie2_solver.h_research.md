# Research: sources/linux/drivers/accel/amdxdna/aie2_solver.h

## Purpose
- Declares the solver-facing QoS, partition, clock-level, and callback contracts used by the AIE2 column-allocation engine.

## Important APIs/Data Structures
- Request and capability types: `struct aie_part`, `struct aie_qos_cap`, `struct aie_qos`, `struct cdo_parts`, `struct alloc_requests`.
- Callback and init contracts: `struct xrs_action_load`, `struct xrs_action_ops`, `struct clk_list_info`, `struct init_config`.
- Exported APIs: `xrsm_init()`, `xrs_allocate_resource()`, `xrs_release_resource()`.
- Power policy enum: `enum power_level`.

## Control Flow
- This header provides the data model for solver requests rather than executable logic.
- `struct init_config` defines all runtime inputs the implementation needs: clock levels, device handle for logging, total column count, and backend callbacks for load, unload, and default-DPM updates.

## Dependencies
- The implementation file `aie2_solver.c` is the primary consumer.
- `aie2_pci.c` populates `struct init_config` and drives the exported APIs during hardware-context lifecycle events.

## Integration Points
- Sits between device-specific firmware context management and generic resource-allocation policy.
- The header’s QoS fields are mirrored by hardware-context state populated from userspace create-context requests.

## Risks
- Semantic mismatches between userspace QoS expectations and these scalar fields would produce valid-looking but incorrect solver behavior.
- The callback contract is minimal; new solver actions or power modes require synchronized updates to both header and implementation.

## Test/Build Signals
- Build signals: type compatibility between `aie2_solver.c` and its callers.
- Runtime signals: correct request marshaling into the solver and consistent callback invocation during allocation and release.
