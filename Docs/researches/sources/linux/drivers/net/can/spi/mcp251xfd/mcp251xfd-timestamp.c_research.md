# Research: sources/linux/drivers/net/can/spi/mcp251xfd/mcp251xfd-timestamp.c

## Purpose
`mcp251xfd-timestamp.c` converts the MCP251xFD 32-bit hardware time base counter into kernel nanosecond timestamps for RX frames, TX echo completions, and error frames.

## Important APIs/data structures
The public APIs are `mcp251xfd_timestamp_init()`, `mcp251xfd_timestamp_start()`, and `mcp251xfd_timestamp_stop()`. The file configures `struct cyclecounter`, `struct timecounter`, and a delayed work item embedded in `struct mcp251xfd_priv`.

## Control flow
Initialization installs `mcp251xfd_timestamp_raw_read()` as the cyclecounter read callback, sets a 32-bit mask, and computes the multiplier from the CAN clock. Start initializes the timecounter with current real time and schedules periodic delayed work. The work function reads the timecounter to extend the 32-bit counter before wraparound, then reschedules itself. Stop cancels delayed work synchronously.

## Dependencies
It depends on Linux clocksource/timecounter helpers, workqueue APIs, `mcp251xfd_get_timestamp_raw()` from the header, and the core driver's `MCP251XFD_TIMESTAMP_WORK_DELAY_SEC` wrap-safety constant.

## Integration points
Core chip start initializes the hardware timestamp counter register and starts this software extension. RX, TEF, and error paths call timestamp helpers from `mcp251xfd.h` that use `priv->tc`.

## Risks
If delayed work is not scheduled often enough, the 32-bit counter can wrap and timestamps can jump. Register read errors are logged but the callback returns zero, so persistent SPI failures can produce inaccurate timestamps.

## Test/build signals
Runtime signals include hardware timestamp availability via ethtool, monotonic RX/TX timestamps during sustained traffic, no timestamp read error logs, and cancellation during interface close or IRQ failure without lingering work.
