# Research: sources/linux/drivers/net/ethernet/stmicro/stmmac/stmmac_xdp.h

## Purpose

This header exposes the STMMAC XDP setup interface and DMA attributes used for AF_XDP zero-copy receive buffers.

## Important APIs/data structures

`STMMAC_RX_DMA_ATTR` combines `DMA_ATTR_SKIP_CPU_SYNC` and `DMA_ATTR_WEAK_ORDERING` for XSK pool DMA mapping. The declared APIs are `stmmac_xdp_setup_pool()` for AF_XDP pool changes and `stmmac_xdp_set_prog()` for BPF/XDP program changes.

## Control flow

The header does not implement flow. Callers use `stmmac_xdp_set_prog()` to attach or detach an XDP program and `stmmac_xdp_setup_pool()` to bind or unbind an XSK pool to a queue.

## Dependencies

It relies on STMMAC private structures, `struct xsk_buff_pool`, `struct bpf_prog`, and `struct netlink_ext_ack` being visible to including translation units. DMA attribute macros come from kernel DMA headers included elsewhere in the build.

## Integration points

The STMMAC netdev BPF setup path includes this header to call into `stmmac_xdp.c`. RX/TX queue code uses the resulting private state, while AF_XDP setup uses the same queue indexes as the netdev's RX/TX queues.

## Risks

The DMA attributes skip CPU sync and use weak ordering, so they must match the driver's zero-copy buffer ownership model. The header does not encode the runtime restrictions enforced by the implementation, such as no jumbo XDP and minimum XSK frame size.

## Test/build signals

Compile coverage confirms that XDP setup declarations are consistent. Runtime validation comes from BPF attach/detach and XSK pool setup paths in the implementation.
