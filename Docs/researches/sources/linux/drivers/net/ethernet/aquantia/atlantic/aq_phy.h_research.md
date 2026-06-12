# Research: sources/linux/drivers/net/ethernet/aquantia/atlantic/aq_phy.h

## Purpose
`aq_phy.h` declares PHY and MDIO helper functions for the Atlantic driver and centralizes the PHY ID sentinel used by `aq_phy.c`, NIC initialization, and B0 PTP GPIO timestamp support.

## Important APIs/Data Structures
- `HW_ATL_PHY_ID_MAX` is both the scan limit and sentinel for an unknown/uninitialized PHY ID.
- `aq_mdio_busy_wait()`, `aq_mdio_read_word()`, and `aq_mdio_write_word()` expose raw MDIO-interface operations.
- `aq_phy_read_reg()` and `aq_phy_write_reg()` expose semaphore-protected MMD register access.
- `aq_phy_init_phy_id()` and `aq_phy_init()` discover and validate PHY identity.
- `aq_phy_disable_ptp()` disables problematic PHY PTP functionality.

## Control Flow
The header has declarations only. Implementation control flow is in `aq_phy.c`; callers typically initialize PHY state after hardware reset and before normal datapath startup, then use read/write helpers for special PHY-side features.

## Dependencies
It includes Linux `mdio.h`, low-level Atlantic register headers `hw_atl_llh.h` and `hw_atl_llh_internal.h`, plus `aq_hw_utils.h` and `aq_hw.h`.

## Integration Points
`aq_nic.c` uses this API during NIC initialization. `hw_atl_b0.c` uses it for external PTP timestamp GPIO control and synchronization timestamp reads. The helpers depend on `struct aq_hw_s` fields such as `phy_id`.

## Risks
- Including low-level hardware headers in this public header exposes register accessor dependencies to every PHY helper consumer.
- The sentinel value must remain larger than valid PHY addresses; changes to scan range or hardware layout must preserve that contract.

## Test/Build Signals
Build success proves low-level register accessors and MDIO constants are available. Runtime signals include successful PHY ID discovery, valid PMA/PMD device ID reads, and stable PTP GPIO register access through B0 hardware paths.
