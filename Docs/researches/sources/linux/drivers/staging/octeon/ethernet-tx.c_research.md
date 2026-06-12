# Research: sources/linux/drivers/staging/octeon/ethernet-tx.c

## Purpose
Implements Octeon Ethernet transmit paths for hardware PKO queues and software POW forwarding, plus TX skb cleanup.

## Important APIs/Data Structures
Exports `cvm_oct_xmit()`, `cvm_oct_xmit_pow()`, `cvm_oct_tx_initialize()`, `cvm_oct_tx_shutdown()`, and `cvm_oct_tx_shutdown_dev()`. Per-port state uses `struct octeon_ethernet::tx_free_list[]`, FAU counters, `union cvmx_pko_command_word0`, and `union cvmx_buf_ptr`.

## Control Flow
`cvm_oct_xmit()` chooses QoS, optionally linearizes excessive fragments, pads small CN3XXX half-duplex packets, builds PKO command and buffer/gather pointers, enables hardware checksum when possible, accounts outstanding skbs through FAU counters, stops the netdev queue on depth pressure, sends via PKO, and frees completed skbs outside locks. `cvm_oct_xmit_pow()` allocates WQE and packet buffers, copies skb data, fills work metadata, submits to POW, updates stats, and consumes the skb. A timer IRQ schedules a tasklet to clean all ports' TX free lists.

## Dependencies
Depends on Octeon PKO/POW/FAU/FPA/scratch helpers, skb fragment APIs, netdev queue control, optional XFRM/netfilter cleanup, and shared device/global timing state.

## Integration Points
Netdev ops in `ethernet.c` use normal or POW transmit callbacks. Probe initializes the cleanup watchdog; remove shuts it down and drains per-device queues.

## Risks
The skb reuse optimization changes normal Linux skb ownership and is disabled when netfilter is enabled. FAU accounting must match hardware completions or queues can stall/leak. Queue-depth handling always returns `NETDEV_TX_OK`, so drops are internal.

## Test/Build Signals
TX should advance stats, support fragmented skbs up to gather limits, wake stopped queues after cleanup, avoid leaks on module removal, and deliver POW virtual-device traffic to the configured send group.
