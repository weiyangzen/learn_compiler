# Research: sources/linux/tools/perf/util/arm-spe-decoder/arm-spe-pkt-decoder.c

## Purpose
This file decodes raw Arm SPE packet bytes into `arm_spe_pkt` structures and formats packets into human-readable descriptions. It handles packet header recognition, payload length extraction, little-endian payload reads, padding coalescing, alignment packets, and detailed text for events, operation types, addresses, counters, context, timestamps, and data sources.

## Important APIs/data structures
Public functions are `arm_spe_pkt_name()`, `arm_spe_get_packet()`, and `arm_spe_pkt_desc()`. Internal helpers include `arm_spe_payload_len()`, `arm_spe_get_payload()`, packet-specific getters, `arm_spe_do_get_packet()`, `arm_spe_pkt_out_string()`, and description helpers for events, op types, addresses, and counters. The central data structure is `struct arm_spe_pkt`.

## Control flow
`arm_spe_get_packet()` calls `arm_spe_do_get_packet()` and then coalesces consecutive zero PAD bytes up to 16 bytes. The packet decoder clears the packet, checks for empty input, handles fixed headers for PAD, END, TIMESTAMP, EVENTS, SOURCE, CONTEXT, OP_TYPE, and extended headers, then recognizes address and counter encodings through masks. Payload-bearing helpers compute byte length from header bits and read 1, 2, 4, or 8 little-endian bytes. Description dispatch in `arm_spe_pkt_desc()` calls specialized helpers and falls back to raw payload/index formatting on errors.

## Dependencies
The implementation depends on `arm-spe-pkt-decoder.h` for header masks, indexes, event definitions, and bitfield macros. It uses Linux unaligned little-endian accessors, bit operations, `vsnprintf()`, and standard C string/stdio facilities.

## Integration points
`arm-spe-decoder.c` consumes `arm_spe_get_packet()` to assemble records. Diagnostic and dump paths can use `arm_spe_pkt_desc()` for textual packet output. Packet names and descriptions are the common decoding vocabulary for higher-level Arm SPE tooling.

## Risks
`arm_spe_pkt_name()` indexes the name table directly and assumes valid enum values. Extended header handling treats a single-byte extended header as a bad packet rather than need-more-bytes, which affects streaming callers. Description formatting must fit `ARM_SPE_PKT_DESC_MAX`-style buffers; truncation is detected but then the public descriptor falls back only when helper errors are reported. New SPE encodings require updates in both decode and description paths.

## Test/build signals
Unit-style tests should feed every header class, all payload sizes, short buffers returning `ARM_SPE_NEED_MORE_BYTES`, bad headers returning `ARM_SPE_BAD_PACKET`, extended alignment packets, PAD runs, event bit combinations, op subclasses including SVE/SME/GCS, address indexes, counter indexes, and descriptor fallback paths.
