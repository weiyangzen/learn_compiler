# Research: sources/linux/drivers/gpu/drm/amd/ras/rascore/ras_psp.h

## Purpose
`ras_psp.h` declares PSP and RAS TA state, GPU memory blocks, firmware load/unload payloads, and the public PSP RAS API used by core, UMC, and error injection flows.

## Important APIs/Data Structures
Key structures include `ras_ta_image_header`, `ras_psp_sys_status`, `ras_ta_init_param`, `gpu_mem_block`, `ras_psp_ip_func`, `ras_psp_ring`, `psp_cmd_resp`, `ras_psp_ctx`, `ras_ta_fw_bin`, `ras_ta_ctx`, `ras_psp`, `ras_psp_ta_load`, and `ras_psp_ta_unload`. Public APIs cover sw/hw init/fini, firmware load/unload, error trigger, address query, and command support checks.

## Control Flow
The header defines state used across lifecycle phases: sw init initializes mutexes/system callbacks, hw init selects versioned ring ops, firmware load/unload updates TA context, and runtime commands use TA context/session data.

## Dependencies
It includes `ras.h` and `ras_ta_if.h`, and forward-declares TA command payload types.

## Integration Points
`ras_psp.c` implements the API, `ras_psp_v13_0.c` provides ring write-pointer operations, `ras_umc.c` uses address query, and `ras_core.c` manages lifecycle.

## Risks
`gpu_mem_block` refcounting is manual and shared across multiple command paths. `external_mutex` is untyped and supplied by platform code. TA image version is read from a fixed firmware header offset.

## Test/Build Signals
Build should check all TA interface types are visible. Tests should validate memory block refcount transitions, session id propagation, preload status sync, and command support decisions.
