# Research: sources/linux/drivers/gpu/host1x/hw/debug_hw.c

## Purpose
Provides common debug decoding of host1x channel command streams and gather buffers.

## Important APIs/data structures
`host1x_debug_ops` exposes `show_channel_cdma`, `show_channel_fifo`, and `show_mlocks` via functions supplied by companion generation-specific debug files. Internal decoders parse opcode words, gather addresses, and CDMA job sync queues.

## Control flow
Debug output reads command words from channel FIFO/CDMA contexts, decodes opcodes into readable form, optionally maps gather buffers and prints bounded command ranges, then walks queued jobs to show gather metadata.

## Dependencies
Depends on `debug.h` output callbacks, host1x opcode formats, CDMA/job structures, and generation-specific FIFO/CDMA register readers.

## Integration points
Included by each host1xXX init file after the relevant register headers, then called from generic debugfs/status paths.

## Risks
Debug mapping of gather buffers must tolerate failed mappings and avoid excessive output. Opcode decoding must stay consistent with `opcodes.h` and hardware generation features.

## Test/build signals
Runtime signal is readable debugfs channel dumps with decoded opcodes and gathers. Build signal is successful inclusion for every `HOST1X_HW` variant.
