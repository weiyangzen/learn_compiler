# Research: sources/linux/drivers/gpu/host1x/debug.h

## Purpose
Defines the output abstraction shared by generic and hardware-specific debug dump code.

## Important APIs/data structures
`struct output` carries a callback, context, and scratch buffer. Inline writers target `seq_file` or printk, and prototypes expose debug init/deinit/dump plus formatted output helpers.

## Control flow
Generic debug code creates an `output` for seq_file or printk; hardware debug decoders call `host1x_debug_output()` and `host1x_debug_cont()` to stream formatted lines.

## Dependencies
Uses seq_file and printk APIs plus host1x forward declarations. It also declares the `host1x_debug_trace_cmdbuf` control consumed by CDMA/channel tracing.

## Integration points
Included by `debug.c`, `hw/debug_hw*.c`, CDMA, and channel hardware paths.

## Risks
The fixed buffer size means individual formatted lines should remain bounded. Callback implementations must respect continuation semantics.

## Test/build signals
Compile validation comes from both seq_file and printk call sites. Runtime validation is coherent `status`/`status_all` output without truncated critical fields.
