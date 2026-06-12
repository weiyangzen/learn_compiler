# Research: sources/linux/include/linux/mtd/ftl.h

## Purpose
Describes the on-flash erase-unit header and block allocation encodings for the legacy Flash Translation Layer format.

## Important APIs/data structures
`erase_unit_header_t` maps the FTL erase-unit header fields including tuple signatures, erase counts, logical and physical unit ranges, formatted size, BAM offset, alternate header offset, flags, and terminator tuple. Macros decode block allocation entries, including free, deleted, control, data, replacement, and bad block states.

Local declaration scan: 13 macros, 0 struct declarations, 0 enum declarations. Notable declarations include no named local structs or enums detected by the simple scan.

## Control flow
There is no executable flow; FTL code reads an erase-unit header, interprets flags such as `HIDDEN_AREA`, `REVERSE_POLARITY`, and `DOUBLE_BAI`, then scans block allocation entries with the `BLOCK_*` macros.

## Dependencies
The header assumes fixed-width integer typedefs such as `uint8_t`, `uint16_t`, and `uint32_t` are available through surrounding kernel includes. Direct include scan: none.

## Integration points
Consumed by FTL block translation code that layers block-device semantics over raw MTD erase units and interprets the media layout originally defined by PCMCIA/flash FTL implementations.

## Risks
The structure mirrors persistent media format, so field order, size, and polarity semantics must not change. Translators must preserve 32-bit block allocation values exactly and avoid sign extension in `BLOCK_ADDRESS()` and `BLOCK_NUMBER()` calculations.

## Test/build signals
Compile coverage comes from FTL translation users. Functional signals include mounting known FTL images, detecting erase-unit headers, and mapping free/deleted/bad block allocation entries correctly.
