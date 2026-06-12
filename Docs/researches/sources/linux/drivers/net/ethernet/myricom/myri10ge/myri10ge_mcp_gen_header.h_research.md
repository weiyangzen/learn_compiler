# Research: sources/linux/drivers/net/ethernet/myricom/myri10ge/myri10ge_mcp_gen_header.h

## Purpose

`myri10ge_mcp_gen_header.h` defines the generic MCP firmware image header used to validate and inspect Myri-10G firmware loaded into device SRAM or adopted from a running card.

## Important APIs/data structures

- `MCP_HEADER_PTR_OFFSET` is the firmware-image offset where the header pointer is stored.
- `MCP_TYPE_*` constants identify firmware image types; the driver expects Ethernet firmware.
- `struct mcp_gen_header` describes compile-time fields, runtime SRAM/string metadata, optional extension fields, MSI-X table address, features, EEPROM header address, and LED pattern fields.
- `struct zmcp_info` describes compressed/zero-copy MCP metadata.

## Control flow

- This header has no executable flow.
- `myri10ge.c` reads the header pointer from firmware data or SRAM, validates the type/version, copies version strings, reads SRAM size/string specs, and optionally manipulates LED pattern fields.
- Callers must compare `header_length` against field offsets before using extension fields.

## Dependencies

- Uses big-endian firmware type fields and native unsigned layout expected by firmware.
- Consumed by the firmware loading, adoption, probe, and LED-identification paths in `myri10ge.c`.

## Integration points

- Connects Linux firmware blobs to the runtime driver through a stable header contract.
- Supports both hotplug firmware loading and adoption of already-running firmware.
- LED identify support depends on optional `led_pattern` fields being present.

## Risks

- Header offset or length corruption is treated as bad firmware and aborts loading/adoption.
- Extension fields require length checks; using newer fields without checking older firmware would be unsafe.
- Type constants must match firmware byte order and image generation tools.

## Test/build signals

- Firmware load should find a sane aligned header offset and `MCP_TYPE_ETH`.
- Driver logs should show accepted firmware version matching required major/minor.
- LED identify should gracefully report unsupported firmware when `led_pattern` is absent.
