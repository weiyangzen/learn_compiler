# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/aqua_vanjaram.c

## Purpose
`aqua_vanjaram.c` provides Aqua Vanjaram ASIC-specific SOC setup. It initializes doorbell layout, computes and switches XCP partition modes, maps partition resources to IP instance masks, initializes SDMA/VCN/JPEG/AID metadata, and dumps PCIE/XGMI/WAFL/USR register state.

## Important APIs/Data Structures
- Public functions include `aqua_vanjaram_doorbell_index_init()`, `aqua_vanjaram_init_soc_config()`, and `aqua_vanjaram_get_reg_state()`.
- `aqua_vanjaram_xcp_funcs` implements `amdgpu_xcp_mgr_funcs` callbacks for partition switching, querying, resource info, IP details, and memory ID lookup.
- `struct aqua_reg_list` describes SMN register ranges for diagnostic state dumps.
- Static register-list arrays cover PCIE, XGMI, WAFL, USR, and USR_1 state.

## Control Flow
SOC init derives SDMA instance counts and AID mask from SDMA harvest state, normalizes VCN/JPEG counts from logical masks, initializes the XCP manager, updates supported modes, and initializes the IP map. Partition switching validates requested or automatic mode against supported XCP and NPS combinations, optionally locks KFD, runs pre-switch hooks, calls the GFX partition switch callback, reinitializes XCP state, and runs post-switch hooks. Register-state reads validate buffer size, walk register ranges, read SMN/PCIe data, and fill common headers for the requested state type.

## Dependencies
The file depends on AMDGPU core, SOC15 register helpers, register-state structures, XCP declarations, GFX/GFXHUB/SDMA partition callbacks, IP mapping, GMC NPS callbacks, KFD locking, ACPI memory info, PCI config helpers, and SMN register access.

## Integration Points
It binds Aqua Vanjaram into common XCP management, KFD partition transitions, GFX partitioning, memory-partition compatibility, IP instance mapping, doorbell assignment, and debug/register-state capture paths.

## Risks
- Partition compatibility depends on matching XCC counts, SDMA/VCN/JPEG counts, and GMC NPS modes.
- `aqua_vanjaram_xcp_mgr_init()` mutates the global callback table by clearing `switch_partition_mode` for SR-IOV VF.
- VCN IP functions are marked TODO, so VCN partition lifecycle operations may be incomplete.
- Register-state dump code assumes fixed maximum instance counts and upstream PCI bridge availability.
- USR_1 dump sets the common header state type to `AMDGPU_REG_STATE_TYPE_USR`, which may confuse consumers expecting the requested type.

## Test/Build Signals
Build signals include available Aqua Vanjaram register-state structures and partition callback symbols. Runtime signals include valid supported/available partition modes, successful KFD-safe partition switches, correct XCP resource sysfs data, stable doorbell assignments, and register-state reads returning positive structure sizes or expected `-EINVAL`/`-EOVERFLOW`.
