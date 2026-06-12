# Research: sources/linux/drivers/net/ethernet/broadcom/bnxt/bnxt_xdp.h

## Purpose
`bnxt_xdp.h` declares the BNXT XDP interface used by RX, TX, netdevice BPF setup, and XDP metadata paths. It exposes the driver's XDP buffer wrapper and all helper functions implemented in `bnxt_xdp.c`.

## Important APIs and Data Structures
- `DECLARE_STATIC_KEY_FALSE(bnxt_xdp_locking_key)` declares the static branch used to optionally lock XDP TX rings.
- `struct bnxt_xdp_buff` embeds `struct xdp_buff` and adds `rxcmp`, `rxcmp1`, and `cmp_type` fields so metadata helpers can inspect BNXT RX completion context.
- TX/RX helper prototypes include `bnxt_xmit_bd()`, `bnxt_tx_int_xdp()`, `bnxt_rx_xdp()`, `bnxt_xdp_xmit()`, `bnxt_xdp_attached()`, and `bnxt_xdp_buff_init()`.
- Buffer/SKB/metadata helpers are `bnxt_xdp_buff_frags_free()`, `bnxt_xdp_build_skb()`, and `bnxt_xdp_rx_hash()`.

## Control Flow
- RX code initializes an XDP buffer, checks attachment, runs `bnxt_rx_xdp()`, frees fragments on consumed/drop paths, or builds an SKB when passing to the stack.
- TX completion code calls `bnxt_tx_int_xdp()` to reclaim XDP_TX and XDP_REDIRECT descriptors.
- Netdevice operations call `bnxt_xdp()` for program setup and `bnxt_xdp_xmit()` for redirect transmit.
- Metadata paths can cast the XDP context to `struct bnxt_xdp_buff` and call `bnxt_xdp_rx_hash()`.

## Dependencies
- The header assumes BNXT core types such as `struct bnxt`, `struct bnxt_tx_ring_info`, `struct bnxt_rx_ring_info`, `struct bnxt_napi`, and `struct bnxt_sw_tx_bd`.
- It also depends on Linux XDP/BPF types including `struct xdp_buff`, `struct xdp_frame`, `struct netdev_bpf`, `struct xdp_md`, and `enum xdp_rss_hash_type`.
- The completion pointers refer to BNXT hardware completion structs `struct rx_cmp` and `struct rx_cmp_ext`.

## Integration Points
- Included by `bnxt_xdp.c` for implementation and by BNXT RX/TX/core netdevice paths that need XDP hooks.
- The static key declaration is shared with code that decides whether to lock XDP TX rings.
- `struct bnxt_xdp_buff` is the common data carrier between RX completion parsing and XDP metadata reporting.

## Risks
- The metadata helper relies on `struct bnxt_xdp_buff` being layout-compatible with a base `struct xdp_buff` pointer passed as `struct xdp_md`; changing field order would break that cast.
- Prototypes expose buffer ownership-sensitive helpers. Callers must respect whether a consumed XDP action keeps, recycles, or transfers the RX page.
- No compile-time config stubs are provided here, so all including objects must be built in contexts where XDP types are available.

## Test and Build Signals
- Compile coverage should include all BNXT files that include the header and kernel configs with XDP support.
- Runtime behavior is validated through XDP program attach/detach, RX action handling, XDP redirect transmit, fragmented XDP, SKB build from XDP buffers, and RSS hash metadata queries.
