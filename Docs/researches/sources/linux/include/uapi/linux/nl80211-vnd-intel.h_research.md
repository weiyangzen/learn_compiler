# Research: sources/linux/include/uapi/linux/nl80211-vnd-intel.h

## Purpose
This UAPI header defines Intel-specific nl80211 vendor command identifiers and vendor attributes for iwlwifi/iwlmei interaction with Intel CSME-managed Wi-Fi ownership and connection state. It allows user space to query CSME connection information, request host ownership, and receive roaming-forbidden events.

## Important APIs/data structures
The header exposes constants and enumerations:

- `INTEL_OUI` identifies Intel vendor commands under nl80211 vendor infrastructure.
- `enum iwl_mvm_vendor_cmd` defines `IWL_MVM_VENDOR_CMD_GET_CSME_CONN_INFO`, `IWL_MVM_VENDOR_CMD_HOST_GET_OWNERSHIP`, and `IWL_MVM_VENDOR_CMD_ROAMING_FORBIDDEN_EVENT`.
- `enum iwl_vendor_auth_akm_mode` defines authentication modes such as open, RSNA, RSNA PSK, and SAE.
- `enum iwl_mvm_vendor_attr` defines netlink attributes for interface address, station/AP address, SSID, station cipher, roaming forbidden status, authentication mode, channel number, band, collocated channel, and collocated AP address.

Like many netlink UAPI headers, attributes end with count and max sentinels: `NUM_IWL_MVM_VENDOR_ATTR` and `MAX_IWL_MVM_VENDOR_ATTR`.

## Control flow
The most important flow is documented in the comment for `IWL_MVM_VENDOR_CMD_HOST_GET_OWNERSHIP`. When CSME owns the Wi-Fi device and has an active connection, the kernel asserts RFKILL with a device-not-owned reason. User space queries CSME connection information, checks for a matching profile, configures wpa_supplicant for the exact BSSID and frequency, prevents full scans, asks iwlmei to request ownership, waits for ownership transfer, observes RFKILL being lifted, then reconnects quickly enough to preserve connectivity and reports the host connection back to CSME.

`IWL_MVM_VENDOR_CMD_ROAMING_FORBIDDEN_EVENT` sends event attributes indicating whether roaming is allowed for a given virtual interface address.

## Dependencies
This header is self-contained and has no includes. It depends conceptually on nl80211 vendor command framing, the Intel OUI, iwlwifi, iwlmei, RFKILL integration, NetworkManager or equivalent user-space networking orchestration, and wpa_supplicant configuration.

## Integration points
Kernel drivers use these ids when registering and emitting Intel vendor commands through cfg80211/nl80211. User-space network managers consume them to coordinate ownership transfer from CSME firmware to the host driver. Attribute ids integrate with nl80211 vendor messages and must be interpreted using the expected data types from the comments: MAC addresses, binary SSID, u8 status values, u32 authentication mode, u8 channel and band values, and u32 collocated channel.

The ownership handoff flow is a cross-component integration point between CSME firmware, iwlmei, iwlwifi, RFKILL, NetworkManager, and wpa_supplicant.

## Risks
The main behavioral risk is failing the ownership handoff timing or configuration flow, causing loss of connectivity when the host takes over from CSME. User space must avoid full scans and connect to the specific BSSID/frequency provided by CSME. Misinterpreting attribute types or band values can cause invalid connection setup, especially for 6 GHz collocated AP information.

The enum values are ABI constants. Renumbering commands or attributes would break existing user-space consumers. The comments also contain an operational dependency on RFKILL reason handling; user-space behavior that ignores that state may race with device ownership.

## Test/build signals
Build signals are limited to successful inclusion and stable enum values. Runtime tests should validate nl80211 vendor command registration with `INTEL_OUI`, parsing of CSME connection info attributes, ownership request behavior with and without an active CSME connection, RFKILL transition handling, roaming-forbidden event delivery, authentication mode mapping, and correct handling of 2.4 GHz, 5 GHz, and 6 GHz band attributes.
