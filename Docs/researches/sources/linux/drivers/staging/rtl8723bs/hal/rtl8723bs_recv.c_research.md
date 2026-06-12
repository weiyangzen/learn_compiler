# Research: sources/linux/drivers/staging/rtl8723bs/hal/rtl8723bs_recv.c

## Purpose
This file implements the SDIO receive buffer pipeline for RTL8723BS. It initializes receive buffers, parses RX descriptors, copies packets out of SDIO aggregate buffers into `recv_frame` SKBs, updates PHY information, dispatches normal frames to the receive core, and diverts C2H packets to firmware-event handling.

## Important APIs and Data Structures
Public APIs are `rtl8723bs_init_recv_priv()` and `rtl8723bs_free_recv_priv()`. The tasklet `rtl8723bs_recv_tasklet()` is the core receive worker. Important helpers include `update_recvframe_attrib()`, `update_recvframe_phyinfo()`, `rtl8723bs_c2h_packet_handler()`, `try_alloc_recvframe()`, `rx_crc_err()`, and `pkt_exceeds_tail()`. Key structures are `struct recv_buf`, `union recv_frame`, `struct recv_stat`, `struct rxreport_8723b`, `struct phy_stat`, `struct odm_packet_info`, `struct rx_pkt_attrib`, `struct recv_priv`, and `struct hal_com_data`.

## Control Flow
Initialization allocates aligned `recv_buf` storage, allocates backing SKBs, puts buffers on the free queue, and sets up the receive tasklet. The tasklet dequeues pending SDIO buffers, walks each aggregate by descriptor offset, allocates a `recv_frame`, decodes descriptor fields into attributes, drops CRC/ICV failures, bounds-checks packet length against buffer tail, allocates a packet SKB with alignment padding, copies payload, optionally strips FCS, advances over driver info, and either calls `rtw_recv_entry()` for normal frames or handles C2H packets. PHY info handling builds ODM packet metadata from BSSID, RA, TA, station lookup, beacon state, and data rate, calls `odm_phy_status_query()`, updates station RSSI, and calls `rtl8723b_process_phy_info()` for relevant packets.

## Dependencies
The file depends on `drv_types.h`, `rtl8723b_hal.h`, receive descriptor definitions, Linux SKB allocation, tasklets, list queues, ODM PHY status query, Realtek MLME helpers, station lookup, C2H work-command helpers, and RX configuration bits such as `RCR_ACRC32`, `RCR_APPFCS`, and `RCR_APP_BA_SSN`.

## Integration Points
`sdio_ops.c` reads RX FIFO data into `recv_buf` objects and enqueues them before scheduling this tasklet. `rtl8723b_rxdesc.c` receives filtered PHY-status frames from this file. C2H CCX reports call `CCX_FwC2HTxRpt_8723b()`, while other C2H packets are sent to `rtw_c2h_packet_wk_cmd()`.

## Risks
Length accounting is sensitive: descriptor size, driver-info size, duplicated `shift_sz` addition, packet length, and 8-byte aggregate rounding must match hardware layout. Buffer allocation failures requeue or drop work and can throttle RX. CRC handling depends on `ReceiveConfig`. C2H packets share the RX FIFO path, so malformed lengths can affect event delivery. The tasklet must not race with free path during shutdown.

## Test and Build Signals
Build signals include receive descriptor and ODM packet definitions resolving. Runtime signals include initialized receive queues, RX FIFO interrupts producing pending buffers, successful delivery to `rtw_recv_entry()`, PHY statistics updating for beacons/to-self frames, correct C2H routing, and clean tasklet shutdown with all SKBs freed.
