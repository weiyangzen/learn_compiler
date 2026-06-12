# Research: sources/linux/drivers/gpu/host1x/hw/opcodes.h

## Purpose
Defines inline constructors for host1x command stream words used in CDMA push buffers and gather buffers.

## Important APIs/data structures
Includes host-class field builders for wait/load/increment/indoff operations and opcode builders for setclass, incr, nonincr, mask, immediate, restart, gather, wide gather, stream ID, payload, and MLOCK acquire/release. `HOST1X_OPCODE_NOP` aliases a zero-length nonincrementing write.

## Control flow
Submission code combines these helpers into two-word or four-word push-buffer slots; hardware decoders execute the resulting command stream.

## Dependencies
Depends on uclass register field macros included by each hardware header before this file.

## Integration points
Central to `channel_hw.c`, `cdma_hw.c`, and debug opcode decoding, ensuring command generation uses consistent bit layouts.

## Risks
Bitfield mistakes are catastrophic because they directly program hardware commands. Wide-gather and stream-ID opcodes must only be used on generations that support them.

## Test/build signals
Build signal is inline use across all hardware variants. Runtime signals are valid command execution, debug decode consistency, and no invalid gather/address errors.
