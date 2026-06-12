# Research: sources/linux/drivers/net/wireless/intel/iwlwifi/mld/phy.h

## Purpose
This header defines per-channel-context MLD PHY private state and declares PHY firmware command helpers.

## Important APIs/Data Structures
- `struct iwl_mld_phy` stores firmware PHY id, cached chandef, channel load caused by the NIC, averaged channel load caused by others, and the parent MLD pointer.
- `iwl_mld_phy_from_mac80211()` casts a mac80211 channel context `drv_priv` to MLD PHY state.
- `iwl_mld_cleanup_phy()` uses the local cleanup macro for restart cleanup.
- Declarations cover PHY id allocation, firmware action commands, chandef selection, control-position conversion, PHY config command sending, and chandef update.

## Control Flow
Users attach `struct iwl_mld_phy` to mac80211 channel contexts, update the zeroed-on-restart group during context lifetime, and preserve channel-load metrics across hardware restart as documented by the struct layout.

## Dependencies
The header includes `mld.h` and therefore depends on MLD context types, cfg80211 channel definitions, and mac80211 channel context private data sizing.

## Integration Points
`phy.c` implements the declared APIs. `mlo.c` reads `avg_channel_load_not_by_us` for EMLSR decisions, and channel context management uses the cached chandef and firmware id.

## Risks
The split between fields cleaned on hardware restart and fields that survive restart is semantically important. Incorrect cleanup could lose channel-load history or retain stale firmware ids.

## Test/Build Signals
The struct and inline accessor are compile-time integration points with mac80211 `drv_priv`. KUnit export in the implementation covers PHY id allocation behavior.
