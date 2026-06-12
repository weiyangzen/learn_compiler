# Research: sources/linux/drivers/net/ethernet/amazon/ena/ena_xdp.h

## Purpose
`ena_xdp.h` declares ENA XDP APIs and inline helpers used by ENA netdev and XDP implementation files. It defines XDP MTU limits, queue-index classification, internal XDP action bits, capability validation, and the inline RX-side XDP execution routine.

## Important APIs/data structures
`ENA_XDP_MAX_MTU` computes the largest MTU compatible with one ENA page-backed RX buffer, Ethernet/VLAN/FCS overhead, XDP headroom, and skb shared info tailroom. `ENA_IS_XDP_INDEX()` identifies dedicated XDP TX rings. `enum ENA_XDP_ACTIONS` maps internal PASS/TX/REDIRECT/DROP bits, and `ENA_XDP_FORWARDED` groups TX and REDIRECT.

Declared functions cover XDP queue creation, BPF program exchange, XDP NAPI polling, XDP frame transmit, netdev XDP transmit, BPF setup, and RX queue info registration.

Inline helpers report adapter/ring XDP presence, validate queue count, validate whether XDP is allowed for current MTU and queue capacity, and run an XDP program on an RX buffer.

## Control flow
`ena_xdp_allowed()` rejects XDP if current MTU exceeds `ENA_XDP_MAX_MTU` or if doubling the active queue count would exceed max IO queues. `ena_xdp_execute()` reads the ring's BPF program, runs it, converts XDP verdicts into ENA internal actions, handles `XDP_TX` by converting the buffer to an `xdp_frame` and sending it on the paired XDP ring, handles redirects through `xdp_do_redirect()`, logs exceptions for aborted/invalid actions, and updates per-ring XDP stats.

## Dependencies
The header depends on `ena_netdev.h` for adapter/ring/stat definitions and on Linux BPF/XDP trace APIs. It calls kernel XDP helpers, ENA TX helpers declared elsewhere, and ENA stat update helpers.

## Integration points
`ena_netdev.c` uses `ena_xdp_present_ring()` and `ena_xdp_execute()` in RX polling, `ENA_IS_XDP_INDEX()` in queue lifecycle paths, and `ena_xdp_allowed()` for MTU/channel/XDP setup decisions. `ena_xdp.c` implements the declared functions.

## Risks
The inline execution path runs in NAPI context and must keep ownership clear for buffers passed to TX or redirect. `XDP_TX` uses a shared XDP TX queue protected by `xdp_tx_lock`; incorrect pairing or missing locking can corrupt TX rings. The MTU formula is tied to ENA page size and skb tailroom assumptions. Unsupported multi-buffer XDP is handled outside this header, but this header's max MTU and action flags must remain consistent with that limitation.

## Test/build signals
Build signal is successful compilation against current XDP and BPF trace APIs. Runtime signals include valid XDP feature advertising based on queue count, attach rejection for too-large MTU, accurate XDP per-action stats, successful `XDP_TX` loopback, redirect flush behavior, and no leaks or double returns for XDP frames.
