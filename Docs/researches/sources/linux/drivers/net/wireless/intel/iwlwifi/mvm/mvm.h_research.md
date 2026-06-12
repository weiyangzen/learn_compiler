# Research: sources/linux/drivers/net/wireless/intel/iwlwifi/mvm/mvm.h

## Purpose
This header is the central contract for the Intel iwlwifi MVM op-mode. It defines the main driver-private state, per-interface and per-link state, PHY context bookkeeping, power-save and low-latency policy state, scan and traffic accounting state, PTP state, and prototypes for nearly every MVM subsystem used by the implementation files in this directory.

## Important APIs/Data Structures
The core data structure is `struct iwl_mvm`, which owns the transport, firmware, cfg, PHY DB, mac80211 hardware, locks, notification wait state, RX/TX queue mappings, NVM data and sections, firmware runtime, station maps, scan state, debugfs state, PHY contexts, time events, keys, power state, thermal state, quota cache, PTP data, FTM state, BA reorder maps, monitor state, MEI/CSME state, and global status bits.

Important per-object structures include `struct iwl_mvm_vif`, `struct iwl_mvm_vif_link_info`, `struct iwl_mvm_phy_ctxt`, `struct iwl_mvm_time_event_data`, `struct iwl_mvm_tcm`, `struct iwl_mvm_baid_data`, `struct iwl_mvm_dqa_txq_info`, `struct iwl_mvm_tvqm_txq_info`, `struct ptp_data`, and `struct iwl_mvm_acs_survey`. Key enums and macros describe power schemes, scan status, low-latency causes, SMPS requesters, queue status, TDLS channel-switch state, firmware status bits, and helper conversions between mac80211 and firmware IDs.

The header exports prototypes for startup and shutdown, TX/RX, NVM loading, PHY context updates, MAC context and binding management, scan, power, WoWLAN, BT coexistence, beacon filtering, regulatory/MCC handling, FTM, TDLS, PTP, security keys, RFI, channel switch, remain-on-channel, and mac80211 callbacks. Inline helpers such as `iwl_mvm_vif_from_mac80211`, `iwl_mvm_sta_from_staid_rcu`, `iwl_mvm_firmware_running`, `iwl_mvm_is_lar_supported`, `iwl_mvm_has_mld_api`, `iwl_mvm_has_rlc_offload`, `iwl_mvm_get_valid_tx_ant`, `iwl_mvm_quota_cmd_get_quota`, and `iwl_mvm_set_chan_info` encode common state access and firmware capability tests.

## Control Flow
The header does not implement a standalone workflow, but it shapes the driver flow. `struct iwl_mvm` is allocated during op-mode start, filled from firmware, transport, NVM, and mac80211 setup, then shared across all subsystem calls. RX notification handlers, mac80211 callbacks, work items, and firmware command paths all operate on this object under `mvm->mutex`, RCU, spinlocks, or worker-specific locking.

Per-interface control usually starts from a mac80211 object and reaches MVM private state with `iwl_mvm_vif_from_mac80211` or station/link helpers. Channel operations reference `iwl_mvm_phy_ctxt`, power operations update `struct iwl_mvm_vif` fields and send firmware commands, scan operations update global scan fields, and regulatory code updates `mvm->nvm_data`, `mvm->lar_regdom_set`, and MCC state.

## Dependencies
The header depends on Linux kernel list, spinlock, mutex guard, LED, thermal, PTP, ktime, IPv6, EWMA, RCU, workqueue, waitqueue, and mac80211/cfg80211 concepts. It includes iwlwifi transport, op-mode, firmware file/runtime/debug, NVM, ACPI, MEI, station, firmware API, constants, config, and NVM parsing headers.

## Integration Points
Implementation files include this header to share the same state layout and prototypes. In this work item, `nvm.c` uses NVM fields and regulatory prototypes, `offloading.c` uses WoWLAN IPv6 state in `struct iwl_mvm_vif`, `ops.c` owns op-mode lifecycle and RX dispatch declared here, `phy-ctxt.c` manipulates `struct iwl_mvm_phy_ctxt`, `power.c` updates per-vif power fields, `ptp.c` operates on `struct ptp_data`, `quota.c` reads PHY context bindings and low-latency state, and `rfi.c` exposes the RFI prototypes declared near the end of the header.

## Risks
This is a wide internal ABI. Field lifetime and locking rules are critical because RX paths, mac80211 callbacks, firmware workers, debugfs, and power management all access shared state. RCU-protected station and vif arrays must not be dereferenced outside their documented protection. Firmware capability helper logic controls command layout selection, so stale or mismatched feature predicates can select an incompatible command version. Many fields are conditional on build options, which can hide build breakage unless multiple configurations are compiled.

## Test/Build Signals
Useful build signals are successful MVM compilation with and without debugfs, thermal, LED, IPv6, and PM sleep support. Runtime signals include successful op-mode registration, firmware start and stop, interface add/remove, scan, association, power-save updates, WoWLAN offload, PTP registration, RFI notification handling, and absence of lockdep, RCU, or WARN_ON reports around helper use.
