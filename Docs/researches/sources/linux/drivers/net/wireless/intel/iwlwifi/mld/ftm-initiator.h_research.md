# Research: sources/linux/drivers/net/wireless/intel/iwlwifi/mld/ftm-initiator.h

## Purpose
This header defines the FTM initiator state container and exposes MLD ranging APIs.

## Important APIs/data structures
`struct ftm_initiator_data` stores the active `cfg80211_pmsr_request`, requesting `wireless_dev`, and per-peer response counts for burst indexing. It declares `iwl_mld_ftm_start()`, `iwl_mld_handle_ftm_resp_notif()`, and `iwl_mld_ftm_restart_cleanup()`.

## Control flow
The header has no executable flow. It defines the shared state that `ftm-initiator.c` stores in the MLD object and the entry points called by cfg80211 integration and firmware notification/restart paths.

## Dependencies
It relies on cfg80211 PMSR request types, `struct wireless_dev`, MLD core type declarations, firmware RX packet types, and `IWL_TOF_MAX_APS` from firmware location APIs included by users.

## Integration points
MLD core state embeds `struct ftm_initiator_data`. Ranging start, notification dispatch, and restart cleanup code include this header to coordinate active FTM sessions.

## Risks
The response counter array is sized by firmware maximum AP count; callers must ensure request peer counts do not exceed it. The active request pointers are owned by cfg80211/mac80211 flow and must be cleared on normal completion and restart cleanup.

## Test/build signals
Build signals include valid visibility of cfg80211 and firmware types. Runtime signals are one active request at a time, incrementing response counters, and state reset after completion or restart cleanup.
