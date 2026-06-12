# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dm_helpers.h

## Purpose
This header declares helper functions provided by Display Manager to Display Core. It covers GPU-accessible memory, EDID parsing/reading, DP MST payload management, AUX/I2C transactions, DMUB command paths, DSC-related DPCD writes, panel settings, detection, SMU/DMU timeout handling, adaptive sync, and app state queries.

## Important APIs/data structures
- Memory helpers: `dm_helpers_allocate_gpu_mem()` and `dm_helpers_free_gpu_mem()`.
- EDID/sink helpers: `dm_helpers_parse_edid_caps()`, `dm_helpers_read_local_edid()`, `dm_helpers_get_sbios_edid()`, MCCS capability and VCP helpers.
- DP/MST helpers: branch info update, payload allocation table write/clear, ACT polling, payload allocation send, MST manager start/stop/update, DSC enable and hblank reduction writes.
- Transport helpers: DPCD read/write, I2C submit, fused I/O execution, DMUB AUX and set-config sync.
- Platform/display helpers: clock setting, periodic detection, PHYD32 clock, outbox interrupt control, panel setting init/override, adaptive sync support, fullscreen/HDR queries.

## Control flow
The header has no implementations. Control flows from DC algorithms and link management into DM-owned platform callbacks implemented elsewhere. Many APIs return `bool` or status enums to let DC decide whether to continue, retry, or fall back.

## Dependencies
The header includes `dc_types.h` and `dc.h`, forward-declares MST/AUX/set-config types, and relies on DC structures such as `dc_context`, `dc_link`, `dc_stream_state`, `dc_sink`, `dc_clocks`, and DMUB command payloads.

## Integration points
This is one of the main integration contracts between hardware-independent Display Core and OS/platform-specific Display Manager. It connects link discovery, MST topology, AUX/I2C transport, firmware command execution, clocks, panel policy, and user-visible state back into DC.

## Risks
Because the functions are externally implemented, DC behavior depends on exact platform semantics for timing, retries, memory alignment, and status mapping. MST payload and ACT helpers are especially order-sensitive. `IS_SMU_TIMEOUT(result)` treats `0x0` as timeout/busy, so callers must not conflate it with successful SMU responses.

## Test/build signals
Build signals include all DM implementations matching these prototypes. Runtime signals include successful EDID reads, AUX/I2C transactions, MST allocation/deallocation, DMUB command completion, DSC enable writes, panel override application, and robust timeout reporting.
