# Research: sources/linux/drivers/staging/rtl8723bs/include/rtl8723b_recv.h

## Purpose
Defines RTL8723B-specific receive descriptor interpretation and receive-side initialization hooks for the SDIO variant.

## Important APIs/Data Structures
Includes `rtl8192c_recv.h`. Defines `struct rxreport_8723b`, a bitfield view of RX descriptor DWORDs including packet length, CRC/ICV errors, security, QoS, MACID, TID, sequence/fragment, rate, aggregation count, wake pattern flags, bandwidth, LDPC/STBC, and TSF. Functions include `rtl8723bs_init_recv_priv`, `rtl8723bs_free_recv_priv`, `rtl8723b_query_rx_phy_status`, `rtl8723b_process_phy_info`, `rtl8723b_read_chip_version`, `rtl8723bs_init_default_value`, `rtl8723bs_interface_configure`, and `ReadAdapterInfo8723BS`.

## Control Flow
SDIO receive initialization allocates/initializes receive state. Incoming descriptors are decoded into `recv_frame` attributes, optional PHY status is translated, and adapter/chip information is read during startup.

## Dependencies
Depends on shared receive types from `rtw_recv.h` and legacy PHY status helpers from `rtl8192c_recv.h`.

## Integration Points
Integrates with HAL receive hooks from `hal_intf.h`, generic RX queues in `rtw_recv.h`, chip specification descriptor macros in `rtl8723b_xmit.h`, and adapter-info parsing in `rtl8723b_hal.h`.

## Risks
C bitfield layout is compiler and endian sensitive unless implementation carefully treats descriptor memory. Duplicate/chip-shared helper names can cause confusion. Incorrect descriptor parsing affects security flags, packet length, and wake events.

## Test/Build Signals
Runtime signals include correct packet lengths, CRC/ICV error accounting, QoS/TID recognition, PHY RSSI values, and successful RX after SDIO initialization.
