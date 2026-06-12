# Research: sources/linux/drivers/net/wireless/broadcom/brcm80211/brcmfmac/cyw/fwil_types.h

## Purpose
Declares Cypress-specific firmware-interface payloads used by the vendor plugin for extended event masks and external authentication.

## Important APIs/data structures
`enum brcmf_event_msgs_ext_command` defines commands for the `event_msgs_ext` iovar. `struct brcmf_eventmsgs_ext` carries version, command, mask length, maximum get size, and flexible event mask. External-auth constants define start/abort/fail/success status flags. `struct brcmf_auth_req_status_le` carries auth status/request data: flags, peer MAC, SSID, and PMKID. `struct brcmf_mf_params_le` defines `mgmt_frame` iovar payload fields for auth frame transmission.

## Control flow
`cyw/core.c` fills these structures before calling generic FWIL helpers. Firmware produces compatible event payloads that CYW event handlers parse and translate into cfg80211 actions.

## Dependencies
Includes common `fwil_types.h` and relies on Ethernet, IEEE80211, WLAN PMKID, and counted flexible-array annotations available through the driver header stack.

## Integration points
Used only by the CYW vendor module in this subset. It forms the on-wire/control ABI with CYW firmware iovars.

## Risks
Endianness annotations are part of the ABI; host code must set little-endian fields correctly. Flexible-array lengths must match allocated sizes to avoid malformed firmware commands or parser overreads.

## Test/build signals
Compile checks validate struct names and annotations. Runtime validation comes from event mask activation and SAE/external-auth management-frame flows.
