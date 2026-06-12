# Research: sources/linux/drivers/net/wireless/broadcom/brcm80211/brcmfmac/cyw/core.c

## Purpose
Implements Cypress/Infineon vendor operations for brcmfmac, mainly external SAE authentication, vendor event-number mapping, and `event_msgs_ext` activation.

## Important APIs/data structures
Defines `brcmf_cyw_ops` with `.set_sae_password`, `.alloc_fweh_info`, `.activate_events`, `.get_cfg80211_ops`, and `.register_event_handlers`. Uses `struct brcmf_eventmsgs_ext`, `struct brcmf_auth_req_status_le`, and `struct brcmf_mf_params_le` from `cyw/fwil_types.h`. Vendor event map translates abstract brcmf events to CYW firmware event numbers.

## Control flow
Vendor attach allocates an FWEH handler table sized for CYW event numbers and installs the event map. Event activation builds an `event_msgs_ext` SET_MASK request. cfg80211 ops are overridden for auth management-frame TX and external auth completion. Auth TX builds a `mgmt_frame` iovar payload, waits for firmware TX status/off-channel completion, and reports cfg80211 status. Event handlers convert firmware external-auth requests and received auth frames into cfg80211 callbacks and complete management TX waits.

## Dependencies
Uses Linux cfg80211/802.11 helpers through included core headers, brcmf firmware-interface helpers, FWEH registration, bus/core state, and vendor-dispatch `fwvid` APIs.

## Integration points
Registered by `cyw/module.c`; called by `brcmf_fwvid_*` dispatch from core attach, feature attach, event activation, cfg80211 setup, and SAE configuration paths.

## Risks
Event-number mapping must match CYW firmware exactly. Auth management frame length arithmetic assumes valid 802.11 auth frames. Waiting for completion has timeout behavior visible to supplicant. Incorrect event mask sizing or `event_msgs_ext` format disables needed events.

## Test/build signals
Build as `brcmfmac-cyw`. Runtime signals are successful SAE external-auth association, cfg80211 external auth requests, auth frame RX notifications, and management TX status completion.
