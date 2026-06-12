# Research: sources/linux/drivers/net/ethernet/rocker/rocker_tlv.h

## Purpose
`rocker_tlv.h` defines the inline API and layout rules for Rocker type-length-value payloads. It lets driver code build and parse aligned nested TLV streams inside Rocker DMA descriptors.

## Important APIs/Data Structures
- Alignment constants: `ROCKER_TLV_ALIGNTO`, `ROCKER_TLV_ALIGN()`, and `ROCKER_TLV_HDRLEN`.
- Iteration helpers: `rocker_tlv_next()`, `rocker_tlv_ok()`, `rocker_tlv_for_each()`, and `rocker_tlv_for_each_nested()`.
- Accessors: `rocker_tlv_type()`, `rocker_tlv_data()`, `rocker_tlv_len()`, and scalar getters for `u8`, `u16`, `__be16`, `u32`, and `u64`.
- Builders: `rocker_tlv_put_*()` wrappers, `rocker_tlv_nest_start()`, `rocker_tlv_nest_end()`, and `rocker_tlv_nest_cancel()`.
- Descriptor parsers: `rocker_tlv_parse_nested()` and `rocker_tlv_parse_desc()`.

## Control Flow
Callers append scalar or byte payloads with `rocker_tlv_put_*()`, which delegate to `rocker_tlv_put()` in `rocker_tlv.c`. Nested attributes start as an empty TLV, accumulate child TLVs, and then have their length fixed by `rocker_tlv_nest_end()`. On nested construction failure, `rocker_tlv_nest_cancel()` rewinds `desc_info->tlv_size` to the saved start. Parsers walk aligned TLVs until the remaining byte count can no longer hold a valid header and length.

## Dependencies
The header depends on Linux integer types plus `rocker_hw.h` and `rocker.h` for `struct rocker_tlv` and `struct rocker_desc_info`. It is consumed by both Rocker core and OF-DPA code.

## Integration Points
This is the public TLV contract between software command builders/parsers and Rocker hardware descriptors. It is used by port-settings commands, stats commands, OF-DPA flow/group commands, event parsing, TX fragment descriptors, RX buffer descriptors, and RX completion parsing.

## Risks
Scalar getters perform direct casts from TLV payload memory, so malformed length or alignment assumptions can leak into callers if they do not validate attribute presence and length. The header does not convert host-endian scalar fields; callers must choose host or big-endian wrappers correctly. Nested cancellation rewinds only the local descriptor size and assumes no other side effects. Iteration accepts trailing padding by stopping silently rather than reporting malformed tails.

## Test/Build Signals
Build signals include all Rocker files compiling against these inline helpers. Behavioral signals are correct command serialization, nested TLV lengths, RX/TX descriptor parsing, and event parsing. Unit-style validation should cover alignment math, `rocker_tlv_ok()` boundary cases, nested cancel/end behavior, and typed getter/putter size consistency.
