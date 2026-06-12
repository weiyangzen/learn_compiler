# Research: sources/linux/drivers/infiniband/hw/hfi1/platform.h

## Purpose

This header defines the binary platform-configuration schema and link-tuning constants used by HFI1 platform code. It names table types, field IDs, encoded field masks, cache structures, default constants, port/link capability encodings, and public platform/tuning APIs.

## Important APIs/Data Structures

- `enum platform_config_table_type_encoding` identifies system, port, RX preset, TX preset, QSFP attenuation, and variable settings tables.
- Field enums such as `platform_config_system_table_fields`, `platform_config_port_table_fields`, `platform_config_rx_preset_table_fields`, and `platform_config_tx_preset_table_fields` define per-table field IDs.
- `struct platform_config` stores the raw platform config image pointer and size.
- `struct platform_config_data` and `struct platform_config_cache` hold parsed table pointers, metadata pointers, table counts, and cache-valid state.
- Encodings define QSFP power classes, port type, supported link speeds, link width capabilities, VL capability, MTU capability, local timeout, and tuning method.
- Scratch CSR masks encode integrated-platform port type, attenuation, QSFP max power, TX/RX presets, bitmap version, and checksum.
- Public APIs are `get_platform_config()`, `free_platform_config()`, `get_port_type()`, `set_qsfp_tx()`, and `tune_serdes()`.

## Control Flow

- Platform config parsing code uses table-type and field enums to locate fields in the binary image or scratch-derived cache.
- `platform.c` stores raw data in `struct platform_config`, then uses `get_platform_config_field()` elsewhere to retrieve values by table, index, field, and size.
- Integrated platforms can bypass the binary image for selected values by extracting scratch CSR bitfields described in this header.
- Link startup uses the port type and tuning encodings to choose disconnected, fixed, variable, passive QSFP, active QSFP, or unknown tuning behavior.

## Dependencies

- Requires kernel integer and size types through includers.
- The masks and shifts rely on hardware scratch-register layout and the platform config binary contract.
- The declared APIs depend on `struct hfi1_devdata` and `struct hfi1_pportdata` definitions from HFI1 core headers.

## Integration Points

- `platform.c` is the main consumer of the schema and API declarations.
- Other HFI1 code can call `get_port_type()` and `tune_serdes()` during port initialization.
- QSFP support uses power-class and port/tuning constants to interpret EEPROM bytes and enforce policy.
- Firmware and EPROM code supply the raw platform config image consumed through these structures.

## Risks

- Field enum ordering is part of the binary configuration ABI; reordering values would make existing platform data decode incorrectly.
- Scratch bit masks are hardware-layout contracts. Incorrect shifts or masks can misclassify ports or apply wrong tuning presets.
- Encodings are not always one-to-one with InfiniBand or OPA external values; conversion sites must use the intended enum.
- Cache validity in `struct platform_config_cache` must track the exact META_VERSION/parser behavior, or field lookups can read wrong table layouts.

## Test/Build Signals

- Build signal: enum and prototype changes surface through `platform.c` and any HFI1 initialization callers.
- Config signal: parsed platform tables should expose expected system and port fields through `get_platform_config_field()`.
- Integrated signal: scratch checksum and field extraction should produce plausible port type, attenuation, and preset values.
- Link signal: `tune_serdes()` should map port types and tuning methods defined here into valid 8051 configuration writes.
