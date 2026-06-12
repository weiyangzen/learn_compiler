# Research: sources/linux/include/linux/ti_wilink_st.h

## Purpose
Defines the Texas Instruments WiLink shared-transport interface used by Bluetooth, FM, and GPS protocol drivers sharing a UART.

## Important APIs/Data Structures
`enum proto_type` identifies BT, FM, GPS, and channel count. `struct st_proto_s` describes protocol registration callbacks, channel ID, framing, and private data. Internal state includes `struct st_data_s`, `struct kim_data_s`, firmware script structures, HCI command format, FM/GPS event headers, and `struct ti_st_plat_data`. APIs include `st_register()`, `st_unregister()`, `st_write()`, ST core init/exit, KIM start/stop, low-level PM state functions, and platform callbacks.

## Control Flow
Protocol drivers register with ST. The KIM layer requests UART line discipline installation, downloads firmware scripts, and starts shared transport. RX state machines accumulate channel-specific frames and dispatch to registered protocols. TX queues handle tty write-room limitations and low-power wake transitions.

## Dependencies
The header depends on skbuffs, tty/platform/firmware/completion/spinlock/workqueue types through include context, and protocol drivers must understand channel framing.

## Integration Points
Bluetooth, FM, GPS, UART line discipline, firmware loader, board platform data, and low-level chip power management all meet through this header.

## Risks
State-machine constants and frame lengths must match chip firmware. Registration may be pending during firmware download. TX queues require locking. Packed firmware action structures parse externally supplied `.bts` data.

## Test/Build Signals
Build WiLink ST users. Runtime tests should cover protocol register/unregister, firmware download script parsing, UART write partials, channel demux, sleep/wake PM packets, and platform chip enable/disable callbacks.
