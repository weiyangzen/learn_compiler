# Research: sources/linux/drivers/net/wireless/intel/iwlwifi/iwl-phy-db.h

## Purpose
`iwl-phy-db.h` declares the opaque PHY database API used to store firmware-provided calibration data and replay it to runtime firmware.

## Important APIs/Data Structures
- Opaque `struct iwl_phy_db` hides storage internals from callers.
- `iwl_phy_db_init()` creates a database bound to a transport.
- `iwl_phy_db_free()` releases all copied sections.
- `iwl_phy_db_set_section()` accepts an RX packet containing a PHY DB notification.
- `iwl_send_phy_db_data()` sends collected sections to firmware.

## Control Flow
The header models a lifecycle: allocate after transport/op-mode setup, populate from initialization firmware notifications, send all data to runtime firmware, then free at teardown.

## Dependencies
It includes Linux types, `iwl-op-mode.h`, and `iwl-trans.h` for RX packet and transport-facing declarations.

## Integration Points
Op-mode firmware loading code uses this API without depending on the section storage layout. The implementation integrates with `iwl_trans_send_cmd()`.

## Risks
Callers must preserve the database across the initialization-to-runtime firmware transition; freeing it too early loses calibration data. Passing malformed RX packets to `iwl_phy_db_set_section()` returns errors but cannot repair missing firmware data.

## Test/Build Signals
Build validates user code against the opaque API. Runtime validation is successful PHY DB notification ingestion and successful `iwl_send_phy_db_data()` before runtime firmware operation.
