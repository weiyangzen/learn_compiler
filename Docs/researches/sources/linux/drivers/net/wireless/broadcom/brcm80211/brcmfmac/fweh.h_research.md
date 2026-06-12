# Research: sources/linux/drivers/net/wireless/broadcom/brcm80211/brcmfmac/fweh.h

## Purpose
Defines firmware event codes, status/reason/action constants, Broadcom event packet formats, handler types, event mapping structures, and inline SKB event validation.

## Important APIs/data structures
`enum brcmf_fweh_event_code` is generated from `BRCMF_FWEH_EVENT_ENUM_DEFLIST`, including normal firmware events and abstract vendor-independent events. `struct brcm_ethhdr`, `struct brcmf_event_msg_be`, `struct brcmf_event`, `struct brcmf_event_msg`, and `struct brcmf_if_event` describe wire and host event formats. `struct brcmf_fweh_event_map` maps abstract events to vendor firmware numbers. `struct brcmf_fweh_info` owns the event worker, queue, event mask, mapping, event count, and flexible handler table.

## Control flow
RX code calls `brcmf_fweh_process_skb`, which checks link-control protocol, packet size, optional subtype, Broadcom OUI, and user subtype before delegating to `brcmf_fweh_process_event`. Registered handlers receive host-endian `brcmf_event_msg` plus payload.

## Dependencies
Includes unaligned access, SKB, Ethernet, and interface headers. Depends on `struct brcmf_pub`, `struct brcmf_if`, and cfg80211 forward declarations.

## Integration points
Core RX path, vendor modules, cfg80211 event handlers, P2P setup, and interface lifecycle code all rely on this event contract.

## Risks
Event numeric values are firmware ABI. Abstract event bit avoids collisions but requires vendor maps. Inline packet validation must match firmware encapsulation exactly or events are dropped.

## Test/build signals
Compile checks validate flexible-array sizing. Runtime validation is delivery of scan/association/roam/IF/vendor events with correct status and reason codes.
