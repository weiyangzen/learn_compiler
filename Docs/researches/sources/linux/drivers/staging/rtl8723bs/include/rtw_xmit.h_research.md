# Research: sources/linux/drivers/staging/rtl8723bs/include/rtw_xmit.h

## Purpose
Defines the generic transmit path: TX descriptors, packet attributes, transmit buffers and frames, per-station queues, hardware queues, submit contexts, xmit private state, and TX helper APIs.

## Important APIs/Data Structures
Constants define buffer sizes/counts, queue indexes, descriptor size, and frame tags. IV macros build WEP/TKIP/AES IVs and increment PN. Structures include `tx_desc`, `union txdesc`, `hw_xmit`, `pkt_attrib`, `submit_ctx`, `xmit_buf`, `xmit_frame`, `tx_servq`, `sta_xmit_priv`, `hw_txqueue`, and `xmit_priv`. APIs allocate/free command/data/extension transmit buffers and frames, count stats, build WLAN headers/SNAP, classify/enqueue/coalesce frames, init/free TX state, allocate hardware xmits, transmit skb packets, handle sleeping stations, query rate short GI, QoS ACM, manage pending xmit buffers, run TX thread, get FIFO address, and wait/complete ACK TX.

## Control Flow
Upper network stack passes skb to `rtw_xmit`; code allocates a frame, fills `pkt_attrib`, classifies by priority/station, queues it, coalesces into WLAN format, allocates xmit buffer, and passes it to HAL/SDIO transmit. Management and command frames use reserved command buffers. Submit contexts allow synchronous waits for ACK/status.

## Dependencies
Includes `<linux/completion.h>` and later `xmit_osdep.h`. Uses security `Keytype`/PN, station data, queues, sk_buffs, adapter, and QoS/HT fields.

## Integration Points
Feeds `rtl8723b_xmit.h` descriptor generation, `hal_intf.h` HAL transmit hooks, SDIO transmit page management, AP sleeping-station delivery, security encryption, and MLME management frame generation.

## Risks
Buffer ownership and queue lifetimes are complex. IV macros mutate PN values and must be called exactly once per encrypted frame. Sleeping-station queues can leak or starve. `struct xmit_buf` contains an unmatched `#endif` in the displayed region only because it is conditional around debug fields; build coverage is essential.

## Test/Build Signals
Runtime signals include data and management TX, QoS ordering, encrypted traffic, AP power-save delivery, ACK wait completion, no xmit buffer leaks, and TX thread shutdown.
