# Research: sources/linux/drivers/gpu/host1x/hw/debug_hw_1x01.c

## Purpose
Implements legacy host1x debug register readers for channel CDMA, FIFO, and module locks on host1x01-style register layouts.

## Important APIs/data structures
Provides generation-specific `host1x_debug_show_channel_cdma()`, `host1x_debug_show_channel_fifo()`, and `host1x_debug_show_mlocks()` used by `debug_hw.c` operation tables.

## Control flow
The functions read legacy sync/channel registers for DMA GET/PUT, command FIFO peek data, channel status, and mlock owner state, then format those values through the common debug output interface.

## Dependencies
Depends on host1x01 channel/sync register macros and generic debug/channel/dev structures.

## Integration points
Selected by host1x01 hardware builds through `host1x01_hardware.h` and `debug_hw.c` inclusion, supporting Tegra20/Tegra30 debugfs dumps.

## Risks
Register offsets and bitfield decoders are specific to older hardware; using these helpers with newer layouts would report incorrect state or read wrong MMIO.

## Test/build signals
Runtime signal is meaningful `status_all` FIFO/CDMA/mlock output on host1x01 devices. Compile signal is macro compatibility with the host1x01 hardware header.
