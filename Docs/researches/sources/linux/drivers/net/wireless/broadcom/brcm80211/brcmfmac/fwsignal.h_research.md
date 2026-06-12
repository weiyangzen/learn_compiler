# Research: sources/linux/drivers/net/wireless/broadcom/brcm80211/brcmfmac/fwsignal.h

## Purpose

`fwsignal.h` exposes the public firmware-signalling interface for brcmfmac. It defines firmware FIFO identifiers and declares attach, detach, queueing, packet processing, RX header parsing, RX reorder, interface lifecycle, bus completion, and bus flow-control hooks implemented in `fwsignal.c`.

## Important APIs/Data Structures

- `enum brcmf_fws_fifo` maps firmware FIFO indices to traffic classes: background, best effort, video, voice, broadcast/multicast, ATIM, and count.
- `brcmf_fws_attach` and `brcmf_fws_detach` manage the FWS state object for a driver instance.
- `brcmf_fws_process_skb` prepares outbound SKBs for firmware-signalled transmit.
- `brcmf_fws_hdrpull` parses and removes firmware signal headers from received SKBs.
- `brcmf_fws_queue_skbs` and `brcmf_fws_fc_active` let callers decide whether the firmware-signalling queue and credit control are active.
- Interface and bus hooks keep queue state aligned with network-interface and transport state.

## Control Flow

The header itself has no implementation flow. It defines the call surface used by core/protocol/bus code: attach initializes the module, per-SKB transmit uses `brcmf_fws_process_skb`, receive processing uses `brcmf_fws_hdrpull`, interface creation/removal updates FWS descriptors, and transport completion/blocking events feed back into the queueing engine.

## Dependencies

The declarations refer to `struct brcmf_pub`, `struct brcmf_if`, `struct brcmf_fws_info`, and `struct sk_buff`, which are provided by core brcmfmac and Linux networking headers included by users of this header. The FIFO enum must match the firmware assumptions consumed by `fwsignal.c`.

## Integration Points

This header is the integration contract between `fwsignal.c` and the rest of the driver. Protocol transmit paths use it to enqueue and tag SKBs. Receive paths call into it to consume TLV signalling. Bus code reports flow-block state and TX completion. Interface lifecycle code calls reset/add/delete to keep per-interface firmware queues valid.

## Risks

Changing FIFO order or count can break priority-to-firmware mapping. Changing prototypes affects multiple subsystems because FWS spans protocol, bus, netdevice, and firmware event paths. The header exposes opaque `struct brcmf_fws_info`, so callers must not assume layout; all state access should remain inside the implementation.

## Test/Build Signals

Compilation of all brcmfmac objects is the primary build signal for prototype and enum consistency. Runtime signals include data traffic still flowing with firmware signalling enabled, correct bus-block recovery, and no crashes when interfaces are added or removed while packets are queued.
