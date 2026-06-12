# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_xgmi.h

## Purpose
`amdgpu_xgmi.h` declares the public XGMI data model and service APIs used by AMDGPU code to manage multi-GPU hives, topology, link metrics, reset coordination, RAS, and memory-sharing decisions.

## Important APIs/Data Structures
- `struct amdgpu_hive_info` stores the hive kobject, ID, device list, lock, task barrier, pstate state, reset domain, RAS event manager, reset-on-init work, and requested NPS mode.
- `struct amdgpu_xgmi` is embedded in GMC state and stores node/hive IDs, node segment size, physical-node metadata, hive list node, support flags, RAS pointers, CPU-connectivity flag, and max speed/width.
- `enum amdgpu_xgmi_bw_mode` and `enum amdgpu_xgmi_bw_unit` define bandwidth reporting semantics.
- `struct amdgpu_xgmi_ras` wraps the AMDGPU RAS block object.
- Public functions cover hive acquire/release, add/remove, topology update, pstate, hop/bandwidth/link status, sharing checks, relative physical address calculation, RAS init, reset-on-init, NPS change, early init, and max speed/width override.

## Control Flow
The header establishes a refcounted hive access pattern: callers obtain a `struct amdgpu_hive_info *` with `amdgpu_get_xgmi_hive()` and release it with `amdgpu_put_xgmi_hive()`. It also defines `DEFINE_FREE(xgmi_put_hive, ...)` for cleanup-style automatic release.

## Dependencies
It depends on DRM task barriers and `amdgpu_ras.h`. Types from AMDGPU core, reset domains, workqueues, lists, atomics, mutexes, and GMC are referenced through included or surrounding kernel definitions.

## Integration Points
The declarations are used by GMC setup, PSP topology code, RAS registration, reset flows, P2P memory sharing, sysfs reporting, and ASIC early-init code that fills speed and width information.

## Risks
- Hive objects combine kobject lifetime, reset-domain lifetime, and list membership, so callers must follow the get/put contract.
- `connected_to_cpu`, `max_speed`, and `max_width` are descriptive state; stale values affect bandwidth and topology reporting.
- `amgpu_xgmi_set_max_speed_width()` is exported with a misspelled prefix, so external callers must use the exact declared name.

## Test/Build Signals
Build signals are compile-time agreement between XGMI implementation and consumers. Runtime signals include valid hive references, consistent add/remove behavior, correct sysfs data, P2P same-hive decisions, and successful RAS block registration.
