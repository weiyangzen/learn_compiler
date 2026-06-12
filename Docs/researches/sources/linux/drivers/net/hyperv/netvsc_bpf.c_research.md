# Research: sources/linux/drivers/net/hyperv/netvsc_bpf.c

## Purpose
`netvsc_bpf.c` implements BPF/XDP integration for the Hyper-V netvsc driver. It attaches XDP programs to all synthetic channels, runs XDP programs on copied receive data, propagates XDP programs to an associated VF when possible, and implements `ndo_xdp_xmit` by either forwarding frames to the VF or converting frames to skbs for synthetic transmission.

## Important APIs/data structures
- `netvsc_run_xdp()` runs the channel RCU-protected `bpf_prog` against an `xdp_buff`, updates RX XDP stats, handles redirect/flush state, and returns the XDP action.
- `netvsc_xdp_fraglen()` computes aligned page payload plus `skb_shared_info` space for MTU checks.
- `netvsc_xdp_get()` returns the program installed on channel 0 under RTNL.
- `netvsc_xdp_set()` validates MTU/page limits and LRO incompatibility, adjusts BPF program references, and installs the program pointer on every netvsc channel.
- `netvsc_vf_setxdp()` propagates XDP program changes to an associated VF using its `ndo_bpf`.
- `netvsc_bpf()` is the netdev BPF command dispatcher for `XDP_SETUP_PROG`.
- `netvsc_ndoxdp_xmit()` is the XDP transmit implementation; `netvsc_ndoxdp_xmit_fm()` converts an `xdp_frame` into an skb and submits it through the netvsc transmit helper.

## Control flow
Attach starts with `netvsc_bpf()` under RTNL. It verifies that `nvdev` exists and is not being destroyed, handles `XDP_SETUP_PROG` by calling `netvsc_xdp_set()`, and then attempts to install the same program on the VF. If VF propagation fails, it rolls the synthetic channels back to no XDP program.

`netvsc_xdp_set()` rejects programs when the MTU plus Ethernet header, XDP headroom, and aligned shared-info area would exceed one page, and rejects XDP while LRO is enabled. It increments the new program reference count for all channels except the caller-owned reference, assigns the program pointer on each channel with RCU, then drops old program references once per channel.

Receive-side XDP runs in `netvsc_run_xdp()`. Because netvsc receives data in host shared buffers, it allocates a page, prepares an `xdp_buff` with `NETVSC_XDP_HDRM` headroom, copies the first RSC fragment into the page, runs the BPF program, and handles PASS/TX/DROP/REDIRECT/ABORTED. Redirect success marks the channel for a later `xdp_do_flush()` and accounts packets/bytes as redirected; drop and exception paths free the allocated page.

XDP transmit uses `netvsc_ndoxdp_xmit()`. If a VF is present, running, carrier-up, supports `ndo_xdp_xmit`, netpoll is not active, and datapath state says VF, frames are delegated to the VF. Otherwise the function selects a synthetic queue from the current CPU, converts frames to skbs, records queue/hash state, calls `netvsc_xdp_xmit()`, and updates per-channel XDP TX stats.

## Dependencies
The file depends on netdevice, BPF, XDP, netpoll, RTNL, RCU, page allocation, u64 stats synchronization, and the shared netvsc structures/prototypes in `hyperv_net.h`. It also depends on the front-end driver's `netvsc_xdp_xmit()` implementation and VF netdev operations when VF propagation or VF xmit is available.

## Integration points
The netdev front end reaches this file through `.ndo_bpf` and `.ndo_xdp_xmit` hooks declared elsewhere and through prototypes in `hyperv_net.h`. Receive processing in the RNDIS/netvsc path calls `netvsc_run_xdp()`. NAPI polling in `netvsc.c` observes `nvchan->xdp_flush` and calls `xdp_do_flush()`. VF association state from `struct net_device_context` determines whether attach and xmit can be propagated to the VF.

## Risks
The XDP receive implementation copies packet data into a newly allocated page, so allocation failure and page lifetime are critical. MTU validation assumes the program can run in a single page with fixed headroom; changes to receive layout or headroom must update the check. BPF reference counts are per channel and must remain balanced on attach, replace, rollback, and device teardown. VF propagation can fail after synthetic attach, so rollback must leave both paths consistent. XDP_TX conversion to skb is less direct than native frame transmission and depends on `xdp_build_skb_from_frame()` succeeding.

## Test/build signals
Build signals include successful compilation with the Hyper-V netvsc object set and XDP/BPF headers. Runtime validation should cover XDP attach/detach, rejection with LRO enabled, rejection for oversized MTU, PASS/DROP/REDIRECT/ABORTED actions, redirect flushing from NAPI, VF propagation success and rollback failure, `ndo_xdp_xmit` through VF and synthetic paths, per-channel stats increments, and teardown after a program was installed.
