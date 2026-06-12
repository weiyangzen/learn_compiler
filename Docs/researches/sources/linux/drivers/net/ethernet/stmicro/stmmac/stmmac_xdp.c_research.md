# Research: sources/linux/drivers/net/ethernet/stmicro/stmmac/stmmac_xdp.c

## Purpose

This file implements STMMAC XDP setup control for BPF programs and AF_XDP zero-copy pools. It handles queue-level pool enable/disable, DMA mapping, live queue reconfiguration, XDP feature flags, and incompatibility with jumbo MTUs.

## Important APIs/data structures

Public entry points are `stmmac_xdp_setup_pool()` and `stmmac_xdp_set_prog()`. Queue state uses `struct stmmac_channel`, `priv->af_xdp_zc_qps`, `priv->xdp_prog`, `priv->sph_active`, platform RX/TX queue counts, and XSK pool helpers.

`STMMAC_RX_DMA_ATTR` is defined in the header and used for XSK DMA map/unmap.

## Control flow

Pool enable validates queue bounds against RX and TX queue counts, checks that the XSK frame size can hold at least an Ethernet frame plus two VLAN headers, DMA maps the pool, optionally disables NAPI and RX/TX queues for live update, sets the queue bit, re-enables queues/NAPI, and wakes XSK RX.

Pool disable validates queue and pool existence, optionally disables combined NAPI and queues, synchronizes RCU, unmaps DMA, clears the queue bit, and restores normal RX/TX NAPI and queues.

Program setup rejects XDP with jumbo MTU, clears redirect target features when removing a program, releases/reopens XDP resources if running and enabled state changes, atomically swaps `priv->xdp_prog`, drops the old BPF reference, updates split-header state, and sets redirect-target features when adding a program.

## Dependencies

The file depends on AF_XDP driver helpers from `<net/xdp_sock_drv.h>`, STMMAC queue/NAPI helpers, BPF program lifetime rules, netlink extack, and netdev XDP feature APIs.

## Integration points

The netdev BPF setup path calls these functions for `XDP_SETUP_PROG` and XSK pool setup. The receive/transmit data path observes `priv->xdp_prog` and `af_xdp_zc_qps`, while open/release helpers rebuild queues around XDP mode changes.

## Risks

Live queue updates must disable the correct NAPI instances; enable uses `rx_napi`/`tx_napi` but re-enables `rxtx_napi`, while disable performs the inverse, so this depends on how normal and XDP queue modes are arranged. DMA mapping failures abort enable before setting the queue bit. Jumbo frames are rejected for XDP, and too-small XSK frames are rejected for zero-copy.

## Test/build signals

Build requires XDP/AF_XDP helper declarations. Runtime signals include successful BPF attach/detach, proper extack for jumbo rejection, successful XSK pool map/unmap, queue wakeup success, and correct packet processing after live XDP mode changes.
