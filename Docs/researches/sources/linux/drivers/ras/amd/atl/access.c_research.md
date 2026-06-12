# Research: sources/linux/drivers/ras/amd/atl/access.c

## Purpose
`access.c` provides synchronized AMD Data Fabric indirect configuration reads through FICAA/FICAD registers. It supports instance-specific and broadcast reads and adjusts register-access node IDs on heterogeneous systems.

## Important APIs/Data Structures
- `df_indirect_mutex` serializes access to the FICAA/FICAD register pair.
- `DF_BROADCAST` marks broadcast reads.
- FICAA field masks define instance enable, register number, function number, instance ID, and legacy register-number placement.
- `get_accessible_node()` maps logical nodes to software-visible nodes for heterogeneous DF3.5 and DF4.5 systems.
- Public helpers: `df_indirect_read_instance()` and `df_indirect_read_broadcast()`.

## Control Flow
- Callers enter through instance or broadcast helpers, both of which delegate to `__df_indirect_read()`.
- The node is adjusted for heterogeneous access, bounds-checked against `amd_nb_num()`, and mapped to the node's AMD NB function 4 PCI device.
- FICAA is assembled from function, register, and optional instance fields; legacy systems use alternate FICAA/FICAD offsets and register-number masks.
- The mutex is taken, FICAA is written with `pci_write_config_dword()`, FICAD low is read with `pci_read_config_dword()`, debug output records the access, and the mutex is released.

## Dependencies
- Global `df_cfg` revision and flags from `internal.h` and `core.c`.
- AMD northbridge helpers `amd_nb_num()` and `node_to_amd_nb()`.
- PCI config-space accessors.
- Register fields from `reg_fields.h` through `internal.h`.

## Integration Points
- Used by ATL map/system/UMC discovery code to read Data Fabric registers.
- Supports translation flow in `core.c` by providing hardware configuration inputs.
- Heterogeneous-node handling aligns with MI300 and other DF4.5 layout rules represented in `df_cfg`.

## Risks
- Incorrect `df_cfg.flags.legacy_ficaa` chooses wrong FICAA/FICAD offsets.
- Heterogeneous node remapping must not alter translation IDs, only register access IDs.
- FICAA/FICAD are shared hardware registers; missing mutex coverage would corrupt reads.
- Failure to find function 4 or out-of-bounds nodes returns `-ENODEV`, which prevents translation setup.

## Test/Build Signals
- Compile depends on AMD NB and PCI config APIs.
- Runtime debug messages show node, instance, function, register, and value for each indirect read.
- Hardware tests should cover legacy and current FICAA layouts, broadcast reads, instance reads, and heterogeneous node access.
