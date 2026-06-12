# Research: sources/linux/drivers/net/can/spi/mcp251xfd/mcp251xfd-dump.c

## Purpose
`mcp251xfd-dump.c` builds a binary devcoredump snapshot for MCP251xFD controller failures. It captures selected register spaces and software ring metadata so failures in probe, chip start, interrupt handling, or ECC/SPI paths can be diagnosed after the driver reports a fault.

## Important APIs/data structures
The main public API is `mcp251xfd_dump(const struct mcp251xfd_priv *priv)`, compiled when `CONFIG_DEV_COREDUMP` is enabled. Internal structures include `mcp251xfd_dump_iter`, `mcp251xfd_dump_reg_space`, and `mcp251xfd_dump_ring`. The on-dump ABI comes from `mcp251xfd-dump.h`: object headers, register-value pairs, object type values, ring keys, and `MCP251XFD_DUMP_MAGIC`.

## Control flow
`mcp251xfd_dump()` precomputes object count and file size, allocates a zeroed vmalloc buffer, reserves header space, then appends register, TEF, RX, TX, and END objects. `mcp251xfd_dump_registers()` iterates controller SFR, RAM, and oscillator/device-ID register spaces, reads each via regmap, and emits `<register,value>` records. Ring helpers serialize head, tail, base, FIFO number, object count, and object size. Finally `dev_coredumpv()` hands the buffer to the kernel devcoredump framework.

## Dependencies
This file depends on `linux/devcoredump.h`, regmap bulk reads, vmalloc allocation, MCP251xFD ring structures, and the dump ABI header.

## Integration points
Core driver failure paths call `mcp251xfd_dump()` before stopping the chip or disabling interrupts. The dump is bound to the SPI device and consumed through the kernel's devcoredump userspace interface.

## Risks
Dump generation runs during failure handling, so allocation failure, sleeping I/O, or further regmap errors are possible. The code skips failed register spaces but still emits available data. The binary format is local and versionless beyond object types and magic, so consumers must tolerate missing or reordered objects.

## Test/build signals
Build requires `CONFIG_DEV_COREDUMP`; otherwise `mcp251xfd.h` provides an empty inline stub. Runtime signals are devcoredump files appearing after forced MCP251xFD errors, valid magic/object headers, and logs only warning about dump allocation when memory is constrained.
