# Research: sources/linux/drivers/net/ethernet/intel/ice/ice_adminq_cmd.h

## Purpose
This header defines the Admin Queue command ABI between the ice driver and firmware. It contains packed command payloads, response formats, bit definitions, enum values, and opcode numbers used to configure switch/VSI state, scheduler topology, PHY, port options, NVM, RSS, queues, packages, CGU, health status, and firmware logging.

## Important APIs/Data Structures
- Queue context buffer typedefs define Rx, Tx, full Tx, and TxTime context byte layouts used in AdminQ buffers.
- Switch and VSI structures include `ice_aqc_get_sw_cfg*`, `ice_aqc_set_port_params`, `ice_aqc_add_get_update_free_vsi`, and `ice_aqc_vsi_props`.
- Scheduler structures include Tx topology commands, scheduler element data, move/add/delete buffers, ETS data, rate-limit profiles, and scheduler resource query responses.
- PHY and port option structures include link topology, I2C/SFF EEPROM, LED, GPIO, get/set port option layouts, and speed/split bit definitions.
- NVM structures include read/write/update command layout, activation flags, checksum, package data, pass component tables, and Tx topology user selection TLV.
- Health structures include health status masks, health status codes, scopes, event payloads, and undefined data marker.
- `enum ice_adminq_opc` assigns firmware opcode values for all command groups.

## Control Flow
The header has no executable control flow. It defines the exact wire formats consumed by helper functions elsewhere. A typical AdminQ operation selects an opcode from `enum ice_adminq_opc`, fills the matching command structure with little-endian fields and flag bits, optionally points to an indirect buffer, and submits it through the AdminQ layer.

## Dependencies
It depends on `linux/net/intel/libie/adminq.h` and kernel integer/bit macros made available through included headers. Many listed source files consume definitions from this header indirectly through `ice.h` or directly, especially devlink port split, devlink regions/NVM, Tx scheduler rate code, and health reporting.

## Integration Points
`devlink/port.c` uses port option and NVM activation definitions for split/unsplit. `devlink/devlink.c` uses Tx topology user selection, NVM activation, and device capability/listing contracts. `devlink/health.c` uses health status codes and event element layout. Core queue, RSS, VSI, scheduler, PHY, DCB, package, and CGU code use other command structures.

## Risks
- This is firmware ABI: field size, packing, endian annotations, opcode values, and bit positions must not drift.
- Several structures contain flexible arrays or indirect-buffer address fields, so callers must size buffers correctly.
- Some command bytes are reused with different meanings for request versus response, increasing risk of incorrect flag interpretation.
- Health status lookup code assumes selected enum values match firmware events and that user-facing lookup tables are sorted where searched.
- Changing constants such as port option counts or scheduler layer limits can affect devlink and scheduler behavior.

## Test/Build Signals
Build signals are successful compilation of all AdminQ callers and no sparse/endian warnings. Runtime signals include successful firmware version/capability reads, VSI setup, scheduler operations, port split option queries, NVM read/update flows, RSS configuration, queue add/disable/configure, CGU commands, and health status event decoding.
