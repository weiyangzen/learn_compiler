# Research: sources/linux/drivers/gpu/drm/amd/ras/rascore/ras_psp.c

## Purpose
`ras_psp.c` implements the RAS PSP/TA transport. It manages shared GPU buffers, writes PSP ring frames, waits on fences, loads/unloads RAS TA firmware, invokes TA runtime commands, triggers error injection, and queries address translation through TA when supported.

## Important APIs/Data Structures
Public APIs are PSP sw/hw init/fini, TA firmware load/unload, `ras_psp_trigger_error()`, `ras_psp_query_address()`, and `ras_psp_check_supported_cmd()`. Important state includes `struct ras_psp`, `ras_psp_ctx`, `ras_ta_ctx`, `gpu_mem_block`, PSP command/fence buffers, TA command buffer, and ring memory.

## Control Flow
Software init records PSP system callbacks and initializes mutexes. Hardware init selects versioned ring write-pointer ops and synchronizes preloaded TA status from the system. `send_psp_cmd()` locks command submission, allocates command/fence buffers, fills a PSP command, writes a ring frame, and polls fence completion unless a RAS interrupt appears. TA runtime commands fill shared TA command memory, invoke PSP, validate response/status/interface version, and copy outputs. Firmware load copies TA binary to GPU memory and sends `LOAD_TA`; unload sends `UNLOAD_TA`.

## Dependencies
It depends on `ras.h`, `ras_ta_if.h`, `ras_psp.h`, `ras_psp_v13_0.h`, GFX subblock translation, core GPU memory callbacks, reset locks, and interrupt detection.

## Integration Points
UMC address translation can call `ras_psp_query_address()`. Error injection paths call `ras_psp_trigger_error()`. Core init/fini owns PSP lifecycle. Platform/system callbacks provide GPU memory, TA init parameters, preloaded TA state, and external PSP mutex.

## Risks
Fence wait timeout returns success unless lower layers detect failure; response status is still checked after wait. Shared GPU memory refcounts must remain balanced. Reset-lock trylock failure aborts TA commands. GFX subblock index is reused to encode instance mask for backward compatibility, which is ABI-sensitive.

## Test/Build Signals
Tests should cover missing system callbacks, ring write/readback failure, fence timeout, RAS interrupt during wait, preload vs driver-loaded TA, session mismatch on unload, unsupported TA commands, and GFX/SDMA/VCN instance mask encoding.
