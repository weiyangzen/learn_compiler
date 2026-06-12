# Research: sources/linux/drivers/staging/rtl8723bs/include/rtw_btcoex.h

## Purpose
Declares Bluetooth coexistence notification and control hooks used by WLAN code and BT coexistence logic.

## Important APIs/Data Structures
Defines packet type tags `PACKET_NORMAL`, `PACKET_DHCP`, `PACKET_ARP`, and `PACKET_EAPOL`. Functions are `rtw_btcoex_MediaStatusNotify`, `rtw_btcoex_HaltNotify`, `rtw_btcoex_RejectApAggregatedPacket`, `rtw_btcoex_LPS_Enter`, and `rtw_btcoex_LPS_Leave`.

## Control Flow
Media status changes and halt events notify coexistence logic. BT coexistence can request packet aggregation rejection and coordinate with WLAN low-power entry/leave, likely to avoid timing conflicts with Bluetooth activity.

## Dependencies
Includes `<drv_types.h>` and depends on `struct adapter`.

## Integration Points
Integrates with MLME link-state changes, power-control LPS paths, AP aggregation behavior, and 8723B firmware BT H2C commands declared in `rtl8723b_cmd.h`.

## Risks
Coexistence decisions affect both WLAN throughput and Bluetooth quality. Packet-type tagging is coarse. Power-save interactions must avoid deadlocks or missed wakeups.

## Test/Build Signals
Runtime signals include stable WLAN and BT operation during association, traffic, LPS transitions, and driver halt.
