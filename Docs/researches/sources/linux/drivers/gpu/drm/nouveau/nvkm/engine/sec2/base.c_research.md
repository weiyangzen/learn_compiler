# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/engine/sec2/base.c

## Purpose
- Provides the common SEC2 engine lifecycle: firmware selection, falcon construction, queue setup, interrupt registration, init, fini, and teardown.
- This report is scoped to the listed source file and its directly visible declarations, data, and build entries.

## Important APIs/Data Structures
- Important functions include `nvkm_sec2_finimsg`, `nvkm_sec2_fini`, `nvkm_sec2_init`, `nvkm_sec2_oneinit`, `nvkm_sec2_new_`.
- Important tables/data include `cmd`, `nvkm_sec2`.

## Control Flow
- Construction allocates `struct nvkm_sec2`, loads a firmware interface, constructs the Falcon, and allocates command/message queues.
- Initialization gets the falcon, enables interrupts, starts firmware, and finalization sends an unload command before disabling queues and the falcon.

## Dependencies
- Includes `priv.h`, `core/firmware.h`, `subdev/mc.h`, `subdev/timer.h`, `nvfw/sec2.h`.
- Relies on NVKM core/device/subdev helpers, firmware blobs, and Falcon register/queue abstractions visible through the included headers.

## Integration Points
- Integrates with `nvkm_engine_ctor()`, Falcon queues, `nvkm_firmware_load()`, and ACR bootstrap ownership for SEC2-managed falcons.
- Chip-specific constructors (`*_sec2_new`) are selected by the nouveau device table outside this subset and all converge on the private SEC2 function table.

## Risks
- SEC2 init/fini is handshake-sensitive: lost init/unload messages, queue state mismatches, or interrupt routing mistakes can hang firmware startup or shutdown.
- Firmware path declarations and version gates must stay aligned with the selected chip family, otherwise `nvkm_firmware_load()` can fail before hardware init.
- Timeout paths are important test points because hardware or firmware stalls otherwise look like ordinary initialization failures.

## Test/Build Signals
- Build signals include successful resolution of SEC2, Falcon, ACR, GSP, and NVFW symbols for the enabled chip families.
- Runtime signals include firmware load success, SEC2 init-message receipt, interrupt delivery, ACR bootstrap completion, and clean unload during suspend/remove.
