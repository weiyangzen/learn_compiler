# Research: sources/linux/drivers/infiniband/hw/bng_re/bng_tlv.h

## Purpose
`bng_tlv.h` abstracts command queue field access for commands that may be wrapped in a RoCE TLV header. It lets slow-path command helpers read and write base command fields without duplicating TLV-offset logic at every call site.

## Important APIs/Data Structures
- `struct roce_tlv` contains a firmware TLV header, total size in 16-byte units, and padding for 16-byte alignment.
- `TLV_SIZE` and `TLV_BYTES` describe the aligned TLV header footprint.
- `HAS_TLV_HEADER(msg)` detects TLV encapsulation by checking `cmd_discr` against `CMD_DISCR_TLV_ENCAP`.
- `GET_TLV_DATA(tlv)` returns the payload pointer just after the TLV header.
- Inline accessors cover `cmdq_base` fields: opcode, cookie, response DMA address, response size, command size, and flags.

## Control Flow
Each accessor checks whether a command begins with a TLV header and whether the provided size exceeds `TLV_BYTES`. If encapsulated, it redirects access to the embedded `struct cmdq_base` at `GET_TLV_DATA(req)`; otherwise it uses the base command fields directly. Command size is special: the getter returns `roce_tlv.total_size` for TLV commands, while the setter updates the embedded base command size rather than the TLV header.

## Dependencies
The header depends on `bng_roce_hsi.h` for firmware command structures and discriminator constants. It also relies on Linux endian conversion helpers through included kernel context.

## Integration Points
This file supports command preparation and dispatch paths that need to work with both native and TLV-encapsulated firmware commands. Slow-path send logic can call these helpers to set cookies, response buffers, and flags independent of command encoding.

## Risks
- Callers must pass the true command buffer size; otherwise TLV payload access can be skipped or misdirected.
- The macros cast arbitrary message pointers, so malformed or undersized buffers would become memory-safety risks in kernel context.
- `HAS_TLV_HEADER()` reads the first command halfword before validating size, so callers must only use it on valid command buffers.
- TLV command-size handling has two size concepts, total TLV size and embedded command size, which can drift if callers update the wrong one.

## Test/Build Signals
Build signals come from firmware HSI compatibility and inline accessor type checking. Runtime validation should include both non-TLV and TLV command submissions, with firmware responses proving that opcode, cookie, response address, response size, and flags are encoded where firmware expects them.
