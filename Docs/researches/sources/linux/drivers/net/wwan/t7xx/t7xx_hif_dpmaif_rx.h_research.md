# Research: sources/linux/drivers/net/wwan/t7xx/t7xx_hif_dpmaif_rx.h

## Purpose
This header defines the receive-side DPMAIF packet information table (PIT) contract for the MediaTek t7xx WWAN data path. It gives the RX implementation the descriptor layout, bit fields, packet type values, and exported RX/BAT lifecycle APIs needed to allocate buffers, poll packets, process interrupts, and tear down receive queues.

## Important APIs/data structures
The central data structure is `struct dpmaif_pit`, a little-endian descriptor with a common `header` and either payload descriptor (`pd`) fields or message (`msg`) fields. Payload PIT fields describe data length, buffer identity, continuation, packet type, header offset, queue completion state, and sequence. Message PIT fields carry network type, channel, checksum status, flow/count metadata, hash/protocol information, and queue completion bits. Exported APIs include queue setup/teardown (`t7xx_dpmaif_rxq_init`, `t7xx_dpmaif_rxq_free`), buffer allocation/free (`t7xx_dpmaif_bat_alloc`, `t7xx_dpmaif_bat_free`, `t7xx_dpmaif_rx_buf_alloc`, `t7xx_dpmaif_rx_frag_alloc`), interrupt/poll entry points (`t7xx_dpmaif_irq_rx_done`, `t7xx_dpmaif_napi_rx_poll`), and global stop/clear helpers.

## Control flow
The header does not implement control flow, but it describes the interfaces used by the RX path. Hardware writes PIT entries; NAPI polling consumes those entries; BAT and fragment BAT helpers keep DMA receive buffers available; interrupt handling schedules RX work; stop/clear functions quiesce queues during modem state changes or exception recovery.

## Dependencies
It depends on Linux bit helpers and types plus `t7xx_hif_dpmaif.h` for `struct dpmaif_ctrl`, `struct dpmaif_rx_queue`, and BAT request types. The bit definitions are coupled to DPMAIF hardware descriptor encoding.

## Integration points
The receive queue integrates with `t7xx_netdev.c` through `t7xx_dpmaif_napi_rx_poll` and with DPMAIF interrupt dispatch through `t7xx_dpmaif_irq_rx_done`. Parsed packet type and network interface metadata feed the t7xx CCMNI/WWAN netdev receive path via skb control fields.

## Risks
Descriptor bit masks are hardware ABI: an incorrect mask or endian conversion would corrupt packet length, buffer ID, continuation, or queue accounting. Fragment and BAT allocation APIs must match hardware ownership rules; otherwise RX can leak DMA buffers or reuse buffers still owned by the device. Header-only changes can silently break users if prototypes drift from implementation.

## Test/build signals
Build coverage should compile the t7xx DPMAIF RX implementation and all users of this header. Runtime signals include successful NAPI polling, no RX DMA mapping leaks, correct IPv4/IPv6 packet classification, and stable behavior across modem reset, suspend/resume, and exception handshakes.
