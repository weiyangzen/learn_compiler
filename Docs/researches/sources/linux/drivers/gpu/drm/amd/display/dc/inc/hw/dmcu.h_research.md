# Research: sources/linux/drivers/gpu/drm/amd/display/dc/inc/hw/dmcu.h

## Purpose
`dmcu.h` defines the Display Microcontroller Unit abstraction. It covers firmware state/version tracking, IRAM loading, PSR setup/control, wait-loop tuning, PHY locking, EDID/VSDB mailbox exchange, and secure-display CRC window forwarding when enabled.

## Important APIs/data structures
`enum dmcu_state` distinguishes unloaded, loaded-uninitialized, and running states. `struct dmcu_version` stores interface, ABM, PSR, and build versions. `struct dmcu` stores context, function table, state, version, cached PSR wait-loop number, PSP version, and auto-load flag.

`struct dmcu_funcs` declares `dmcu_init`, `load_iram`, `set_psr_enable`, `setup_psr`, `get_psr_state`, PSR wait-loop get/set, initialization query, PHY lock/unlock, EDID CEA send, AMD VSDB receive, EDID CEA ack receive, and optional secure-display CRC window functions.

## Control flow
Initialization loads firmware into IRAM if needed, transitions DMCU to running, then higher-level display features call into DMCU for PSR, ABM-related firmware interaction, PHY locking, or EDID/VSDB messaging. Secure-display paths optionally forward CRC window updates.

## Dependencies
The header includes `dm_services_types.h` and references `dc_link`, `psr_context`, `dc_psr_state`, `rect`, and `otg_phy_mux` types from the wider DC type environment.

## Integration points
`resource_pool` holds `dmcu`. ABM and PSR features depend on DMCU availability on older hardware, while newer flows may use DMUB alternatives. HWSS and link code can use DMCU for PSR and PHY coordination.

## Risks
State transitions are firmware-sensitive: the comments define expected MCP initialization behavior based on current hardware state. Version mismatches can break PSR/ABM behavior. Mailbox payload lengths and offsets must be validated to avoid malformed EDID/VSDB exchanges.

## Test/build signals
Build signals include DMCU implementations and secure-display conditional compilation. Runtime signals include successful firmware load/init, PSR enable/disable/state reporting, EDID/VSDB mailbox exchange, PHY lock/unlock reliability, and suspend/resume recovery.
