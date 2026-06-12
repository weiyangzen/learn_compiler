# Research: sources/linux/drivers/net/wireless/broadcom/brcm80211/brcmfmac/usb.h

## Purpose
This header defines the public USB transport state shared between `usb.c` and the brcmfmac bus/core layers. It is intentionally small and exposes only transport state, statistics, queue sizing, and request objects.

## Important APIs/Data Structures
`enum brcmf_usb_state` models USB bus lifecycle states: down, firmware download failed, firmware download done, up, and sleep. `struct brcmf_stats` tracks control packet successes and errors. `struct brcmf_usbdev` is the public bus object containing the common `brcmf_bus` pointer, private `brcmf_usbdev_info`, current state, queue counts, MTU, device ID, and chip revision. `struct brcmf_usbreq` wraps a list node, private device pointer, USB URB, and SKB.

## Control Flow
The header has no executable control flow. Its structures are allocated and initialized by `brcmf_usb_attach()` in `usb.c`, then consumed by bus callbacks, URB completion handlers, firmware-download code, and common brcmfmac attach/detach paths.

## Dependencies
The declarations rely on Linux list, URB, and SKB types and on brcmfmac forward-declared bus/private structures. The concrete fields are used by USB runtime code and common brcmfmac bus integration.

## Integration Points
`struct brcmf_usbdev` is embedded as the first field of `struct brcmf_usbdev_info`, allowing casts between public and private transport state. `struct brcmf_usbreq` is the common queue unit for both RX and TX URB pools.

## Risks
Because `brcmf_usbdev` must remain first in the private structure, changing layout assumptions in `usb.c` can break pointer conversions. State additions require auditing PM, firmware-download, and runtime transfer checks. Queue size and MTU fields are relied on when preallocating URBs and SKBs.

## Test/Build Signals
The header is covered by compiling `usb.c`. Build failures should appear quickly if state enum names, request fields, or public bus fields drift from transport code.
