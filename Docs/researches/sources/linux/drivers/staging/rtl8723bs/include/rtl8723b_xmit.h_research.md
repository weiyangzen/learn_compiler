# Research: sources/linux/drivers/staging/rtl8723bs/include/rtl8723b_xmit.h

## Purpose
Defines RTL8723B transmit descriptor layout, descriptor field access macros, rate IDs, and SDIO HAL transmit function declarations.

## Important APIs/Data Structures
Queue select constants map ACs and special queues (`QSLT_BK`, `QSLT_BE`, `QSLT_VI`, `QSLT_VO`, beacon, high, management, command). `struct txdesc_8723b` models the 40-byte TX descriptor bitfields. Macros set and get RX/TX status descriptor fields using little-endian bit accessors. Rate constants include CCK, OFDM, and MCS0-7 descriptors. Functions include `rtl8723b_update_txdesc`, `rtl8723b_fill_fake_txdesc`, `rtl8723bs_hal_init`, `rtl8723bs_hal_deinit`, `rtl8723bs_init_xmit_priv`, `rtl8723bs_free_xmit_priv`, `rtl8723bs_hal_xmit`, `rtl8723bs_mgnt_xmit`, `rtl8723bs_hal_xmitframe_enqueue`, `rtl8723bs_xmit_buf_handler`, `rtl8723bs_xmit_thread`, `BWMapping_8723B`, and `SCMapping_8723B`.

## Control Flow
Generic xmit code builds a `xmit_frame`; chip transmit code maps packet attributes to descriptor fields, assigns queue select, rate, bandwidth, sequence, security, aggregation, and ownership bits, then enqueues the buffer to SDIO. Fake descriptors are used for reserved/null/PS-poll style frames.

## Dependencies
Depends on endian bitfield helpers, `struct xmit_frame`, `struct pkt_attrib`, `struct adapter`, and generic TX structures from `rtw_xmit.h`.

## Integration Points
Connects `rtw_xmit.h` frame queues to RTL8723B descriptors and SDIO transmit handling. Also provides RX status descriptor macros used by receive parsing.

## Risks
Descriptor bit offsets are firmware/hardware ABI. The C bitfield struct is risky for direct memory layout; macros are safer for actual descriptor bytes. Incorrect OWN, queue, rate, or security fields can hang TX or leak plaintext assumptions.

## Test/Build Signals
Runtime signals include successful data and management TX, correct QoS queueing, ACK status, descriptor ownership transitions, and no SDIO TX thread stalls.
