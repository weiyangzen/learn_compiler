# Research: sources/linux/drivers/net/ethernet/marvell/octeon_ep/octep_rx.c

## Purpose
This file implements PF output queue allocation and receive processing. It allocates RX descriptor rings and page buffers, gives credits to hardware, reads hardware packet counters, builds SKBs from DMA-filled pages, handles multi-buffer packets, applies checksum metadata, submits packets through NAPI GRO, and refills consumed descriptors.

## Important APIs/Data Structures
Public APIs are `octep_setup_oqs()`, `octep_free_oqs()`, `octep_oq_dbell_init()`, and `octep_oq_process_rx()`. Internal helpers include `octep_oq_fill_ring_buffers()`, `octep_oq_refill()`, `octep_setup_oq()`, `octep_oq_check_hw_for_pkts()`, `octep_oq_next_pkt()`, and `__octep_oq_process_rx()`. Key data structures are `struct octep_oq`, `struct octep_oq_desc_hw`, `struct octep_rx_buffer`, and response headers from `octep_rx.h`.

## Control Flow
Queue setup allocates an OQ object, coherent descriptor ring, buffer-info array, one page per descriptor, and chip-specific OQ registers. RX polling checks pending packets and, if needed, reads the hardware sent counter. Each packet consumes one or more descriptors: the first page contains the response header, optional extended offload header, and packet data; additional descriptors become skb frags. After processing, consumed descriptors increase `refill_count`; when the threshold is reached, pages are allocated and credited back to hardware.

## Dependencies
The file depends on Linux page allocation, DMA mapping, SKB construction, NAPI GRO, netdevice features, endian conversion, and MMIO. Internal dependencies are PF config, main device state, and RX descriptor definitions.

## Integration Points
`octep_napi_poll()` in `octep_main.c` calls `octep_oq_process_rx()`. Chip-specific register setup fills `pkts_credit_reg` and `pkts_sent_reg`. Firmware-provided `rx_ol_flags` changes the expected RX header layout and checksum handling. Queue stats feed netdev and ethtool reporting.

## Risks
Page allocation or DMA map failures reduce available RX credits and can drop packets. Multi-buffer packet handling depends on `buff_info->len` and `max_single_buffer_size` matching firmware layout. The hardware packet counter logic assumes monotonic counter behavior except for explicit high-value clearing. Incorrect extended-header capability negotiation can shift packet data and corrupt SKBs.

## Test/Build Signals
Build signals include coherent use of `octep_oq` fields and RX header sizes. Runtime signals include OQ allocation logs, RX packet delivery, GRO activity, RX checksum status, refill credit writes, allocation failure counters, and stable behavior for jumbo or fragmented packets.
