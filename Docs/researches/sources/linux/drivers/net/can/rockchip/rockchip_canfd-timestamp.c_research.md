# Research: sources/linux/drivers/net/can/rockchip/rockchip_canfd-timestamp.c

## Purpose
Provides Rockchip CAN FD hardware timestamp conversion and wraparound maintenance. It converts 32-bit controller timestamps into skb hardware timestamps and schedules periodic timecounter reads to avoid missed wraps.

## Important APIs/Data Structures
- `rkcanfd_timestamp_read()` is the `cyclecounter` read callback.
- `rkcanfd_skb_set_timestamp()` writes converted nanoseconds into `skb_shared_hwtstamps`.
- `rkcanfd_timestamp_init()` programs timestamp prescaling and initializes `cyclecounter` parameters.
- `rkcanfd_timestamp_start()`, `rkcanfd_timestamp_stop()`, and `rkcanfd_timestamp_stop_sync()` manage the delayed work lifecycle.

## Control Flow
During chip start, the core calls timestamp init/start. Initialization chooses a divider based on CAN bitrate and clock rate, enables the hardware timestamp counter, computes clocksource mult/shift values, and calculates a delayed-work interval short enough to observe counter wraparound. Start initializes the `timecounter` against real time and schedules delayed work. The worker reads the timecounter and reschedules itself. Stop cancels the work asynchronously or synchronously depending on close/reset context.

## Dependencies
Uses Linux clocksource/cyclecounter/timecounter APIs, delayed work, ktime helpers, and Rockchip register helpers from the shared header.

## Integration Points
Called from `rockchip_canfd-core.c` chip start/stop paths and from RX/TX/error skb timestamping paths.

## Risks
Incorrect divider or work-delay calculation can cause timestamp drift or missed wraparound. The code uses both nominal and data bit timing; data bitrate may be zero or irrelevant when CAN FD is disabled, so initialization relies on CAN core-populated values. Work cancellation must match open/close and bus-off paths to avoid touching reset hardware.

## Test/Build Signals
Runtime signals include `ethtool -T` hardware timestamp support, monotonic timestamps on received and echoed frames, stable timestamps across long-running traffic, and no delayed-work warnings during close, bus-off, module unload, or runtime PM transitions.
