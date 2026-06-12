# Research: sources/linux/drivers/media/i2c/ccs/ccs-data-defs.h

## Purpose

`ccs-data-defs.h` defines the packed on-disk/on-firmware CCS static-data binary format consumed by `ccs-data.c`. It is the wire-format contract for static-data blocks such as version metadata, read-only register overrides, manufacturer registers, rule-based blocks, frame format descriptors, PDAF layout data, license text, and end markers.

## Important APIs/Data Structures

- `CCS_STATIC_DATA_VERSION` identifies the supported static-data format version.
- `struct __ccs_data_length_specifier`, `struct __ccs_data_length_specifier2`, and `struct __ccs_data_length_specifier3` encode variable-size payload lengths.
- `struct __ccs_data_block`, `__ccs_data_block3`, and `__ccs_data_block4` encode generic block headers.
- `enum __ccs_data_block_id` defines block IDs for dummy, version, sensor/module registers, sensor/module rule blocks, sensor/module PDAF pixel locations, license, and end.
- Packed register encodings `__ccs_data_block_regs`, `regs2`, and `regs3` support compact delta and absolute register address/value lists.
- Packed rule structures describe IF rules, FFD rules, manufacturer-specific register rules, and PDAF readout rules.
- Packed PDAF pixel-location structures encode block groups, pixel descriptor groups, offsets, type IDs, and repeat counts.

## Control Flow

This header has no executable control flow. Its definitions drive `ccs-data.c` parsing: the parser reads a generic block header, decodes the length specifier, dispatches on `enum __ccs_data_block_id`, then interprets the payload using the matching packed structs and enums declared here.

## Dependencies

- Includes `ccs-data.h` for the public in-memory data model that parsed binary data is converted into.
- Uses Linux integer types and `__packed` layout assumptions through included kernel headers.
- Its constants are mirrored by parsing logic in `ccs-data.c`; field widths and enum values must remain synchronized.

## Integration Points

- `ccs_data_parse_length_specifier()` interprets the length-specifier structs and `CCS_DATA_LENGTH_SPECIFIER_SIZE_SHIFT`.
- `ccs_data_parse_block_id()` uses `CCS_DATA_BLOCK_HEADER_ID_VERSION_SHIFT` to split version bits from the first block ID.
- Register, FFD, rule, PDAF, license, and end parsing in `ccs-data.c` uses these exact packed layouts.
- Static firmware files requested by `ccs-core.c` must follow this format to populate `sensor->sdata` and `sensor->mdata`.

## Risks

- Any struct packing or field-size change is ABI-breaking for CCS static firmware files.
- The first block has special ID/version encoding, so malformed first-block IDs can make the parser reject otherwise parseable data.
- Several values are big-endian byte arrays rather than native integers; readers must continue converting explicitly.
- The enum contains `CCS_DATA_BLOCK_FFD_PIXELCODE_ORIGINAL_ORDER_PDAF` and `CCS_DATA_BLOCK_FFD_PIXELCODE_VENDOR_PDAF` with the same value, which may be intentional aliasing but can confuse validation logic.

## Test/Build Signals

- Build signal is successful compilation of `ccs-data.c` with these packed definitions.
- Parser tests or probe-time firmware loading should cover all length-specifier variants, register-list encodings, rule block ordering, PDAF layout payloads, and malformed/truncated payload rejection.
