# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/engine/sec2/priv.h

## Purpose
- Defines the private SEC2 contracts shared by base and chip-specific implementations, including firmware interface and function callback structures.
- This report is scoped to the listed source file and its directly visible declarations, data, and build entries.

## Important APIs/Data Structures
- Important functions include `r535_sec2_new`, `gp102_sec2_intr`, `gp102_sec2_initmsg`, `gp102_sec2_nofw`, `gp102_sec2_load`, `gp102_sec2_acr_bld_write_1`, `gp102_sec2_acr_bld_patch_1`, `nvkm_sec2_new_`.
- Important local types include `struct nvkm_sec2_func`, `struct nvkm_sec2_fwif`.

## Control Flow
- This header has no standalone runtime flow; it shapes compilation by declaring state, callback tables, and helper prototypes used by companion C files.
- Control passes through whichever implementation installs the declared callbacks or includes the declared data.

## Dependencies
- Includes `engine/sec2.h`.
- Relies on NVKM core/device/subdev helpers, firmware blobs, and Falcon register/queue abstractions visible through the included headers.

## Integration Points
- Integrates with `nvkm_engine_ctor()`, Falcon queues, `nvkm_firmware_load()`, and ACR bootstrap ownership for SEC2-managed falcons.
- Chip-specific constructors (`*_sec2_new`) are selected by the nouveau device table outside this subset and all converge on the private SEC2 function table.

## Risks
- SEC2 init/fini is handshake-sensitive: lost init/unload messages, queue state mismatches, or interrupt routing mistakes can hang firmware startup or shutdown.
- Firmware path declarations and version gates must stay aligned with the selected chip family, otherwise `nvkm_firmware_load()` can fail before hardware init.

## Test/Build Signals
- Build signals include successful resolution of SEC2, Falcon, ACR, GSP, and NVFW symbols for the enabled chip families.
- Runtime signals include firmware load success, SEC2 init-message receipt, interrupt delivery, ACR bootstrap completion, and clean unload during suspend/remove.
