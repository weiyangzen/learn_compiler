# Research: sources/linux/drivers/net/can/spi/mcp251xfd/mcp251xfd-dump.h

## Purpose
`mcp251xfd-dump.h` defines the compact binary object format used by the MCP251xFD devcoredump implementation. It is not a runtime driver control interface; it is the schema shared by dump creation code and any decoder.

## Important APIs/data structures
The header defines `MCP251XFD_DUMP_MAGIC`, `enum mcp251xfd_dump_object_type`, `enum mcp251xfd_dump_object_ring_key`, `struct mcp251xfd_dump_object_header`, and `struct mcp251xfd_dump_object_reg`. Object types distinguish register data, TEF ring metadata, RX ring metadata, TX ring metadata, and END marker. Ring keys describe fields such as head, tail, base, FIFO number, object count, and object size.

## Control flow
There is no executable control flow. `mcp251xfd-dump.c` fills a sequence of headers followed by typed payload areas; the `offset` and `len` fields in each header locate that payload relative to the dump start.

## Dependencies
The file depends on Linux fixed-width endian types such as `__le32`. It is included only by the dump producer in this source set.

## Integration points
Its ABI is consumed by `mcp251xfd_dump_header()`, `mcp251xfd_dump_registers()`, and ring dump helpers. Userspace tooling that parses MCP251xFD devcoredumps must mirror these definitions.

## Risks
Changing enum values or structure layout would break existing dump parsers. Endianness is explicitly little-endian, so decoders must not treat fields as native-endian. The END type uses `-1`, which is serialized into a 32-bit little-endian field.

## Test/build signals
Compilation of `mcp251xfd-dump.c` validates structure visibility. A useful functional signal is a devcoredump whose headers all contain `MCP251XFD_DUMP_MAGIC`, valid offsets, nonzero register/ring payload lengths, and a final END object.
