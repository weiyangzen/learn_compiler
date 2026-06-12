# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/soc_v1_0.c

## Purpose
`soc_v1_0.c` implements common support for a newer SOC v1.0/GC 12.1 path, including codec reporting, doorbell layout, extended SMN addressing, GRBM selection, allowlisted register reads, reset policy, common IP lifecycle, XCP partition management, SOC topology setup, and register-offset normalization.

## Important APIs/Data Structures
The exported `soc_v1_0_common_ip_block` points to `soc_v1_0_common_ip_funcs`. `soc_v1_0_asic_funcs` provides ASIC callbacks, including `encode_ext_smn_addressing`. `soc_v1_0_xcp_funcs` provides partition switching, partition query, IP detail lookup, resource info, and optionally memory ID lookup. Public helpers include `soc_v1_0_init_soc_config()`, `soc_v1_0_grbm_select()`, `soc_v1_0_normalize_*()`, and `soc_v1_0_encode_ext_smn_addressing()`.

## Control Flow
Early init installs PCIe accessors, chooses ASIC callbacks, sets revision IDs, and enables limited GC 12.1 clock/power flags. Doorbell init maps KIQ, MEC, MES, user queues, SDMA instances, IH, and VCN. XCP control derives or queries current partition mode, validates requested modes against memory partitions and XCC count, locks KFD if needed, runs pre-switch hooks, asks IMU to switch compute partitioning, reinitializes XCP state, and runs post-switch hooks.

## Dependencies
The file depends on AMDGPU IP mapping, IMU, XCP manager, KFD coordination, GFXHUB/GFX/SDMA XCP functions, NBIO, VCN/JPEG/SDMA topology fields, generated GC 12.1 and MP 15 headers, and SOC15 register macros.

## Integration Points
The common IP block integrates with device initialization. `soc_v1_0_init_soc_config()` prepares AID, SDMA, XCP, and IP maps for later blocks. Register normalization helpers support multi-die/MID/XCC register addressing. XCP functions connect compute partitioning to GFX, GFXHUB, SDMA, and optional ACPI NUMA memory information.

## Risks
The local source shows duplicated function signature lines for `soc_v1_0_asic_reset_method()` and `soc_v1_0_query_partition_mode()`, which are compile risks if active. Reset only supports Mode2 under XGMI-to-CPU or MP1 15.0.8 conditions and returns `-EOPNOTSUPP` otherwise. XCP mode validation is sensitive to XCC count, memory partition count, and KFD lock state. Some common clock/power callbacks are stubs.

## Test/Build Signals
Compilation should catch duplicate signatures, missing XCP function symbols, or absent generated register names. Runtime validation should cover SOC config init, XCP supported/available mode calculation, partition switching, doorbell assignment, register normalization, and Mode2 reset behavior.
