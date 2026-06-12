# Research: sources/linux/drivers/net/ethernet/rocker/rocker_tlv.c

## Purpose
`rocker_tlv.c` provides the non-inline implementation for Rocker TLV parsing and appending. These helpers back command, event, TX, RX, and OF-DPA payload construction throughout the Rocker driver.

## Important APIs/Data Structures
- `rocker_tlv_parse()` fills a caller-provided table indexed by TLV type, ignoring type zero and types greater than `maxtype`.
- `rocker_tlv_put()` appends a typed payload to a `rocker_desc_info` buffer, updates `desc_info->tlv_size`, writes header fields, copies payload bytes, and zeroes alignment padding.
- The file operates on `struct rocker_tlv` and `struct rocker_desc_info` definitions from Rocker headers.

## Control Flow
Parsing first zeroes the result array for `maxtype + 1` entries, then iterates the buffer with `rocker_tlv_for_each()`. Each syntactically valid TLV with an allowed positive type overwrites `tb[type]`, so later duplicate attributes win. Appending computes remaining tail room and aligned total size, returns `-EMSGSIZE` if insufficient, writes the TLV at `rocker_tlv_start(desc_info)`, advances `tlv_size`, sets type and unaligned length, copies payload data, and clears pad bytes.

## Dependencies
The file depends on Linux type/string/errno helpers and the inline alignment/iteration accessors in `rocker_tlv.h`. It includes `rocker_hw.h` for TLV layout constants and `rocker_tlv.h` for public declarations.

## Integration Points
All Rocker command builders, OF-DPA command builders, descriptor parsers, event processing, and TX/RX descriptor setup use this helper layer. `rocker_tlv_put()` is the common error boundary for descriptor payload overflow, usually surfaced as `-EMSGSIZE`.

## Risks
`rocker_tlv_put()` calls `memcpy()` even when `attrlen` is zero and `data` is `NULL`; this is relied on by nest-start helpers and depends on zero-length copy behavior. Parsing does not validate required attributes or reject duplicates; callers must perform semantic checks. Type zero is silently ignored. The helpers do not enforce payload alignment or scalar endianness beyond the wrappers in the header.

## Test/Build Signals
Build signals are users of `rocker_tlv_parse()` and `rocker_tlv_put()` across Rocker. Runtime signals include `-EMSGSIZE` from command/TX/RX preparation and `-EIO` from callers when parsed mandatory attributes are missing. Focused tests would cover nested TLVs, duplicate attributes, max-type filtering, alignment padding, and descriptor tail-room exhaustion.
