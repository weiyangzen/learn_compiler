# Research: sources/linux/drivers/net/ethernet/myricom/myri10ge/myri10ge_mcp.h

## Purpose

`myri10ge_mcp.h` defines the firmware ABI used by the Myri-10G driver: command structures, send/receive descriptor formats, firmware SRAM offsets, command opcodes/status codes, feature flags, RSS/TSO constants, interrupt stats layout, and link/filter constants.

## Important APIs/data structures

- `struct mcp_dma_addr`, `struct mcp_slot`, `struct mcp_cmd`, and `struct mcp_cmd_response` describe command/completion exchange formats.
- `struct mcp_kreq_ether_send` and `struct mcp_kreq_ether_recv` are firmware Tx/Rx descriptor formats.
- `enum myri10ge_mcp_cmd_type` lists firmware commands for reset, ring setup, Ethernet up/down, stats DMA, RSS, TSO, MDIO/I2C, DCA, NetQueue, and alignment controls.
- `enum myri10ge_mcp_cmd_status` lists firmware command results mapped by the driver.
- `struct mcp_irq_data` is the firmware-updated stats/interrupt block.

## Control flow

- This header contains no executable flow.
- `myri10ge.c` fills these structures, writes commands/descriptors into device SRAM, and interprets command responses and stats.
- Firmware uses the same ABI to consume descriptors and DMA completion/status data back to host memory.

## Dependencies

- Depends on Linux endian types and checksum types included by consumers.
- ABI uses big-endian fields for most firmware command/descriptor values.
- Constants must match the firmware image versions accepted by the driver.

## Integration points

- Central contract between host driver and Myri-10G MCP firmware.
- Drives feature negotiation in firmware capability probing, RSS setup, TSO setup, stats DMA, multicast filtering, and link state reporting.
- Descriptor flags directly affect Tx checksum, TSO, padding, alignment, and small-packet behavior.

## Risks

- Structure layout, endian handling, and command numbers are firmware ABI; incompatible changes break device operation.
- Some flags intentionally share bit values in different contexts, so misuse can create subtle Tx bugs.
- `struct mcp_irq_data` allows extension at the beginning, requiring driver/firmware size negotiation to remain correct.
- Command support varies by firmware version; callers must handle `-ENOSYS` paths.

## Test/build signals

- Compile-time validation is through users in `myri10ge.c`.
- Runtime signals include successful `MXGEFW_CMD_RESET`, ring-size queries, stats DMA setup, Ethernet up/down, and valid interrupt stats updates.
- Firmware compatibility tests should verify accepted version major/minor and command behavior for old and RSS-capable firmware.
