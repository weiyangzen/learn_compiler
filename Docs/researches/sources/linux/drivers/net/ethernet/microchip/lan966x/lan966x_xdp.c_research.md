# Research: sources/linux/drivers/net/ethernet/microchip/lan966x/lan966x_xdp.c

## Purpose
This file implements XDP support for LAN966x ports when the driver is using FDMA receive/transmit. It installs XDP programs, reloads FDMA page-pool state when XDP presence changes, runs programs on received pages, supports XDP_TX and XDP_REDIRECT, and registers per-port RX queue metadata.

## Important APIs/Data Structures
- `lan966x_xdp()` is the netdev BPF entry point for `XDP_SETUP_PROG`.
- `lan966x_xdp_setup()` swaps `port->xdp_prog` and reloads the FDMA page pool if the global XDP-present state changes.
- `lan966x_xdp_run()` prepares an `xdp_buff` over a received page and maps actions to FDMA return codes.
- `lan966x_xdp_xmit()` sends XDP frames through `lan966x_fdma_xmit_xdpf()`.
- `port->xdp_rxq` is registered by `lan966x_xdp_port_init()` and unregistered by `lan966x_xdp_port_deinit()`.

## Control Flow
Program setup rejects XDP when `lan966x->fdma` is absent. Otherwise it atomically exchanges the program pointer, detects whether the device changed between no-XDP and some-XDP states, and reloads FDMA page-pool resources when needed. On reload failure it restores the old program pointer.

Receive processing initializes an XDP buffer with the page pool geometry, skips the injection frame header plus XDP headroom, runs the BPF program, and converts the action to FDMA handling: pass, transmit back out, redirect, or drop. Invalid and aborted actions are traced and dropped.

## Dependencies
- Linux BPF/XDP helpers from `<linux/bpf.h>`, `<linux/bpf_trace.h>`, and `<linux/filter.h>`.
- LAN966x FDMA helpers including `lan966x_fdma_reload_page_pool()` and `lan966x_fdma_xmit_xdpf()`.
- `IFH_LEN_BYTES`, `FDMA_PASS`, `FDMA_TX`, `FDMA_REDIRECT`, and `FDMA_DROP` from LAN966x driver headers.
- Netdev RX queue registration through `xdp_rxq_info_reg()`.

## Integration Points
- Netdev BPF hooks invoke `lan966x_xdp()`.
- FDMA RX code calls `lan966x_xdp_run()` before building or passing an skb.
- FDMA TX code provides the backing transmit primitive for XDP_TX and ndo_xdp_xmit.
- XDP redirect integrates with the kernel redirect map machinery through `xdp_do_redirect()`.

## Risks
- XDP is unsupported outside FDMA mode, so users get `-EOPNOTSUPP` if the device runs a different RX path.
- `lan966x_xdp_xmit()` stops at the first transmit error and returns the number already sent; callers must handle partial completion.
- Program replacement uses `xchg()` but broader synchronization relies on the surrounding driver RX path respecting program lifetime.
- Page layout assumptions are tied to IFH length, page order, and XDP headroom.

## Test/Build Signals
- Build coverage requires LAN966x plus kernel BPF/XDP support.
- Runtime tests should attach/detach XDP programs, verify reload failure unwinds correctly, and exercise PASS, DROP, TX, REDIRECT, and invalid-action paths.
- Monitor packet counters, XDP exception tracepoints, and page-pool stability while toggling XDP on multiple ports.
