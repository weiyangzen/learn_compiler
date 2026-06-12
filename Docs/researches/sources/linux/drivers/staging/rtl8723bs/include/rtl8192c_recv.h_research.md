# Research: sources/linux/drivers/staging/rtl8723bs/include/rtl8192c_recv.h

## Purpose
Provides shared receive PHY status definitions inherited from the RTL8192C receive path and used by RTL8723B receive processing.

## Important APIs/Data Structures
Defines `MAX_RECVBUF_SZ` as 10240, `struct phy_stat` for raw PHY status fields, and two functions: `rtl8192c_translate_rx_signal_stuff` and `rtl8192c_query_rx_desc_status`.

## Control Flow
RTL8723B receive code can parse a RX descriptor into `recv_frame` attributes and then translate PHY status into signal-quality/RSSI information. This header supplies the legacy helper interface used before or alongside 8723B-specific parsing.

## Dependencies
Depends on `union recv_frame`, `struct recv_stat`, and driver integer types from the RX stack.

## Integration Points
Included by `rtl8723b_recv.h`; its PHY translation functions feed `struct phy_info` in `rtw_recv.h` and station signal tracking in `sta_info.h`.

## Risks
The naming indicates cross-chip reuse. Descriptor format differences between 8192C and 8723B must be accounted for by callers. Raw PHY status layout is hardware-specific and sensitive to packing assumptions.

## Test/Build Signals
Build must resolve the shared helper implementations. Runtime signals include plausible RSSI/signal quality values and correct RX descriptor status on received packets.
