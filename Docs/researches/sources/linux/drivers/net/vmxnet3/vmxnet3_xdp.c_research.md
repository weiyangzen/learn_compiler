# Research: sources/linux/drivers/net/vmxnet3/vmxnet3_xdp.c

## Purpose
`vmxnet3_xdp.c` implements XDP support for the vmxnet3 driver. It attaches and detaches XDP programs, rebuilds receive queues when page-pool DMA semantics change, transmits XDP frames through vmxnet3 TX descriptors, runs XDP programs on received buffers, handles XDP actions, and builds SKBs for `XDP_PASS`.

## Important APIs/Data Structures
- `vmxnet3_xdp()` is the netdev `.ndo_bpf` entry point and currently handles `XDP_SETUP_PROG`.
- `vmxnet3_xdp_set()` validates MTU and LRO constraints, swaps the RCU BPF program pointer, quiesces/rebuilds queues when transitioning between XDP enabled and disabled states, and updates redirect-target features.
- `vmxnet3_xdp_xmit()` is `.ndo_xdp_xmit` for transmitting externally supplied XDP frames.
- `vmxnet3_xdp_xmit_frame()` writes a single XDP frame to a vmxnet3 TX descriptor, using either fresh DMA mapping or page-pool DMA address reuse.
- `vmxnet3_process_xdp()` handles normal RX-ring page-pool packets, and `vmxnet3_process_xdp_small()` handles data-ring packets copied into a page-pool page before XDP processing.
- `vmxnet3_run_xdp()` executes `bpf_prog_run_xdp()` and handles `XDP_PASS`, `XDP_REDIRECT`, `XDP_TX`, `XDP_DROP`, and `XDP_ABORTED`.
- `vmxnet3_build_skb()` converts a passed XDP page into an SKB and marks it recyclable.

## Control Flow
Program attach enters through `vmxnet3_xdp()`. If a new program is present, the MTU must fit `VMXNET3_XDP_MAX_MTU`; LRO is disabled because it conflicts with XDP. If the enabled/disabled state changes while the netdev is running, the driver quiesces the device, swaps the RCU program pointer, resets hardware, destroys and recreates RX queues with adjusted page-pool DMA direction, and reactivates the device.

On receive, the core driver calls `vmxnet3_process_xdp()` for page-pool RX buffers or `vmxnet3_process_xdp_small()` for data-ring buffers. The function prepares an `xdp_buff`, runs the installed BPF program if present, accounts action stats, recycles dropped/redirect-failed pages, converts `XDP_TX` to an `xdp_frame` and sends it back through a selected TX queue, or builds an SKB for `XDP_PASS`. The normal RX path then continues with the returned SKB/action.

On XDP transmit, the driver rejects quiesced/resetting devices and stopped queues, locks the selected netdev TX queue, writes descriptors, updates deferred TX count, and rings the producer when the threshold is reached.

## Dependencies
- Internal vmxnet3 queue/adapter definitions and ring helpers from `vmxnet3_int.h`.
- Public constants and prototypes from `vmxnet3_xdp.h`.
- Linux BPF/XDP APIs, RCU program pointers, page-pool DMA helpers, netdev XDP feature helpers, and DMA synchronization APIs.
- Core driver functions for quiesce/reset/activate, RX queue destroy/create, ring sizing, and page-pool buffer allocation.

## Integration Points
- Wired into `vmxnet3_probe_device()` through `.ndo_bpf`, `.ndo_xdp_xmit`, and `netdev->xdp_features`.
- Receive processing is called from `vmxnet3_drv.c` when RX buffers are XDP/page-pool backed or data-ring packets need XDP handling.
- TX completion in the core driver frees XDP frames based on `VMXNET3_MAP_XDP` buffer metadata.
- EtHTool stats expose XDP packet, TX, redirect, drop, aborted, xmit, and xmit-error counters maintained here.

## Risks
- XDP attach/detach rebuilds RX queues and must preserve reset/quiesce state correctly; missing cleanup can leave stale page-pool DMA mappings.
- `vmxnet3_xdp_xmit_frame()` uses different DMA paths for page-pool-owned frames versus external `ndo_xdp_xmit` frames; mixing map types can leak or double-unmap.
- XDP_TX chooses a TX queue by CPU modulo queue count and must coordinate with normal netdev TX locks and queue stopped state.
- `vmxnet3_process_xdp()` must always refill the RX descriptor after consuming the page; allocation failure turns into drop and can reduce RX availability.
- LRO and XDP are incompatible, and MTU must stay below the single-page XDP frame limit including headroom/tailroom.

## Test/Build Signals
- Build requires vmxnet3 with kernel XDP, BPF, page-pool, and netdev XDP support.
- Runtime tests should attach XDP programs exercising PASS, DROP, ABORTED, TX, and REDIRECT, then confirm ethtool XDP counters and absence of RX refill failures.
- MTU validation should reject values above `VMXNET3_XDP_MAX_MTU` when attaching XDP.
- Feature validation should confirm LRO is cleared while XDP is attached and restored only through normal feature paths after XDP removal.
