# Research: sources/linux/drivers/net/wireless/intel/iwlwifi/mld/link.h

## Purpose
This header defines the MLD per-link private state, probe response notification storage, link cleanup routine, and public link-management APIs.

## Important APIs/data structures
- `struct iwl_probe_resp_data` stores firmware NoA/CSA probe response data plus calculated NoA length.
- `struct iwl_mld_link` stores restart-cleared firmware link state and persistent internal STAs, RSSI/beacon data, AP early keys, silent deactivation, and probe response data.
- `iwl_mld_cleanup_link()` frees probe response data, clears restart-sensitive fields, and frees internal bcast/mcast/monitor stations.
- Public prototypes expose add/remove/activate/deactivate, link modification, missed beacon handling, association update, link grade/channel-load helpers, and beacon filter notification handling.

## Control flow
The inline cleanup function first detaches and RCU-frees probe response data, then clears the restart-cleaned struct group, then frees any internal stations that remain allocated. `NORMALIZE_PERCENT_TO_255()` supports channel-load conversion used by `link.c`.

## Dependencies
It depends on mac80211, `mld.h`, and `sta.h`. It also references firmware notification data types used for probe response and beacon filtering.

## Integration points
`iface.h` embeds `struct iwl_mld_link` in `struct iwl_mld_vif` and stores per-link pointers. `link.c` implements the declared APIs. `key.c` uses IGTK/BIGTK fields. `iface.c` updates probe response data attached to links.

## Risks
The split between restart-cleared fields and persistent fields is critical. Internal station IDs must be freed during cleanup, but persistent pointers like AP early keys and probe data need explicit handling. RCU probe response pointers require correct dereference and free discipline.

## Test/build signals
Restart tests should confirm firmware IDs, active state, queue params, channel context, IGTK/BIGTK fields, and RU block flags are cleared while internal station lifecycle remains valid. Probe response updates should not leak old RCU objects.
