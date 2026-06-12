# Research: sources/linux/tools/perf/util/arm-spe-decoder/arm-spe-decoder.c

## Purpose
This file turns low-level Arm SPE packets into higher-level `arm_spe_record` objects. It manages trace-buffer consumption through a caller-provided callback, skips padding, decodes packet payloads into instruction/data addresses, operation flags, event masks, data source, latency, context id, and timestamp fields.

## Important APIs/data structures
Public APIs are `arm_spe_decoder_new()`, `arm_spe_decoder_free()`, and `arm_spe_decode()`. The main state object is `struct arm_spe_decoder`, containing the trace callback, current buffer window, current packet, and current record. `arm_spe_calc_ip()` normalizes address payloads according to address packet index.

## Control flow
Decoder construction requires `params->get_trace`, stores callback data, and initializes an empty decoder. `arm_spe_get_data()` asks the callback for more trace bytes. `arm_spe_get_next_packet()` refills as needed, calls `arm_spe_get_packet()`, advances the buffer on success, skips PAD packets, and reports bad packets after advancing one byte. `arm_spe_read_record()` clears the current record, then reads packets until `TIMESTAMP` or `END`, updating fields based on packet type and index. `arm_spe_decode()` is a thin wrapper around record reading.

## Dependencies
It depends on `arm-spe-pkt-decoder.h` for packet types, indexes, and bitfield macros. It uses perf auxtrace/debug utilities, Linux bit operations, allocation helpers, and standard integer/string headers.

## Integration points
Higher-level Arm SPE auxtrace code supplies the `get_trace` callback and consumes `decoder->record` after `arm_spe_decode()` returns success. The packet decoder supplies individual packets, while this file performs semantic record assembly.

## Risks
Bad packet handling advances by one byte, which is robust for resynchronization but can drop data. Unsupported address indexes are warned once per index and otherwise left as raw payload. Record termination on timestamp or end assumes packet stream boundaries match SPE record semantics. Address canonicalization encodes Arm64 kernel top-byte and EL rules that must stay aligned with architecture documentation.

## Test/build signals
Build coverage should include Arm SPE support. Runtime tests should feed synthetic packet streams for instruction, branch, previous branch, data virtual/physical addresses, total latency, context, events, data source, operation classes, padding, bad packets, empty trace, and record termination by timestamp and end packet.
