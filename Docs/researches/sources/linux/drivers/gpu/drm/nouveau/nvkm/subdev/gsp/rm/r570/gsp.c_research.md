# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/r570/gsp.c

## Purpose
Implements the R570-specific GSP RM API callbacks that translate Nouveau state into firmware RPC payloads and translate firmware engine indices back into Nouveau engine identities. It is the glue between `struct nvkm_gsp`, the R570 `nvrm/gsp.h` ABI, and the shared R535 RM helper layer.

## Important APIs/Data Structures
Exports `const struct nvkm_rm_api_gsp r570_gsp`. Important callbacks are `r570_gsp_set_rmargs`, `r570_gsp_set_system_info`, `r570_gsp_get_static_info`, `r570_gsp_xlat_mc_engine_idx`, `r570_gsp_drop_post_nocat_record`, and `r570_gsp_sr_data_size`. It fills `GspSystemInfo`, reads `GspStaticConfigInfo`, updates `GspFwWprMeta`, and initializes the internal client/device/subdevice handles cached under `gsp->internal`.

## Control Flow
Boot setup writes shared-memory queue offsets into cached RM arguments, sends system information by RPC, requests static GSP information, records RM BAR page-directory bases, imports framebuffer region data, and then queries GR GPC/TPC masks to populate `gsp->gr`. Suspend/resume changes only the SR power-state fields in the RM arguments. Engine fault or interrupt paths use the MC-engine translator to map R570 firmware indices onto Nouveau subdev types and instances.

## Dependencies
Depends on the shared RM headers `rm/rm.h` and `rm/rpc.h`, R570 generated ABI headers `nvrm/gsp.h`, `nvrm/rpcfn.h`, `nvrm/msgfn.h`, PCI helpers, ACPI helpers gated by config, and `video_is_primary_device`.

## Integration Points
Selected through R570 `struct nvkm_rm_impl` tables and consumed by the generic GSP load/init path. It calls R535 common helpers for ACPI method data, static framebuffer info, and message notification filtering, while relying on R570 GR helpers for topology masks.

## Risks
Structure layout drift with the firmware ABI is the primary risk. Bad MC-engine mappings can report errors on the wrong Nouveau engine. `TASK_SIZE`, PCI mirror information, ACPI data, and WPR metadata fields must match the platform and boot path or RM initialization can fail late.

## Test/Build Signals
Build coverage comes from compiling the R570 GSP RM objects with the generated ABI headers. Runtime signals are successful `GET_GSP_STATIC_INFO` and `GSP_SET_SYSTEM_INFO` RPCs, populated GR counts, absence of RM argument warnings, and correct GSP resume behavior.
