# Research: sources/linux/drivers/net/wireless/intel/iwlwifi/mvm/vendor-cmd.c

## Purpose
This file registers Intel-specific cfg80211 vendor commands and events for the MVM op mode. It exposes CSME connection information, allows the host to request WiAMT/CSME ownership, and emits roaming-forbidden events to userspace.

## Important APIs/data structures
- `iwl_mvm_vendor_cmds_register()` installs vendor command and event arrays into `mvm->hw->wiphy`.
- `iwl_mvm_vendor_get_csme_conn_info()` implements `IWL_MVM_VENDOR_CMD_GET_CSME_CONN_INFO`.
- `iwl_mvm_vendor_host_get_ownership()` implements `IWL_MVM_VENDOR_CMD_HOST_GET_OWNERSHIP`.
- `iwl_mvm_send_roaming_forbidden_event()` allocates and sends `IWL_MVM_VENDOR_CMD_ROAMING_FORBIDDEN_EVENT`.
- `iwl_mvm_vendor_attr_policy` defines netlink validation for Intel vendor attributes such as roaming forbidden, auth mode, channel, SSID, band, colocated channel, and colocated address.
- The command/event tables use `struct wiphy_vendor_command` and `struct nl80211_vendor_cmd_info` with Intel OUI subcommands from `linux/nl80211-vnd-intel.h`.

## Control flow
Registration is simple table assignment during MVM setup: the wiphy receives two vendor commands and one indexed event array. The CSME info command takes `mvm->mutex`, retrieves `struct iwl_mvm_csme_conn_info`, allocates a vendor reply SKB, serializes auth mode, SSID, pairwise cipher, channel, and BSSID attributes, unlocks, and replies through cfg80211. The ownership command locks `mvm->mutex`, calls `iwl_mvm_mei_get_ownership()`, unlocks, and returns that status to cfg80211.

The roaming-forbidden event path allocates a vendor event SKB against the vif wireless device, appends vif address and forbidden-state attributes, sends the event atomically, or frees the SKB on netlink attribute failure.

## Dependencies
The file depends on cfg80211 vendor command/event APIs, netlink attribute policies, mac80211 wiphy conversion helpers, MVM private state, and MEI/CSME helper functions. Attribute IDs and command IDs come from `linux/nl80211-vnd-intel.h`; payload values are sourced from `iwl_mvm_get_csme_conn_info()` and `iwl_mvm_mei_get_ownership()` outside this file.

## Integration points
Userspace accesses these hooks through nl80211 vendor commands under the Intel OUI. The CSME command bridges firmware/MEI connection state into userspace, while host ownership hands control decisions to the MEI integration layer. The roaming-forbidden event is emitted from MVM roaming policy paths and includes the target vif address so userspace can associate the event with a wireless interface.

## Risks
The event function allocates before checking `vif` with `WARN_ON(!vif)`, so a null vif would leak the allocated SKB on that early return path. Reply SKB sizing is fixed at 200 bytes and must remain large enough for all attributes. Attribute policy coverage is partial relative to attributes emitted in the file, so changes to vendor attributes need synchronized validation updates. Mutex coverage is important because CSME state is shared with other MVM/MEI flows.

## Test/build signals
Build signals include successful compilation with `CONFIG_IWLMVM` and availability of Intel vendor nl80211 definitions. Runtime signals include `GET_CSME_CONN_INFO` returning complete attributes when CSME connection data exists, `-EINVAL` when it does not, ownership command propagation from MEI, and observable roaming-forbidden vendor events with vif address and boolean state. Netlink tests should exercise undersized reply behavior, missing CSME state, concurrent ownership requests, and event emission from atomic context.
