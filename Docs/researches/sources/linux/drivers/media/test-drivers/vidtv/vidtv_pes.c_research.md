# Research: sources/linux/drivers/media/test-drivers/vidtv/vidtv_pes.c

## Purpose

This file implements vidtv's PES-to-TS packetizer. It writes PES headers, PTS/DTS fields, optional stuffing, PCR adaptation data, TS headers, and payload bytes for each encoder access unit.

## Important APIs/Data Structures

- `vidtv_pes_op_get_len()` and `vidtv_pes_h_get_len()` compute optional and total PES header lengths.
- `vidtv_pes_write_pts_dts()` serializes timestamp fields with marker bits.
- `vidtv_pes_write_h()` writes the PES start code, length, optional header, PTS/DTS, and PES stuffing.
- `vidtv_pes_write_pcr_bits()` serializes PCR base/extension from the 27 MHz clock.
- `vidtv_pes_write_ts_h()` writes a TS header and optional adaptation/stuffing fields.
- `vidtv_pes_write_into()` is the exported access-unit packetizer.

## Control Flow

- Packetization starts by aligning the destination offset to a TS packet boundary if needed.
- For each TS packet, the writer computes available payload space after TS header, optional first PES header, requested PES stuffing, and first-packet PCR adaptation data.
- It writes the TS header, writes the PES header only once at the payload start, copies as much access-unit data as fits, and repeats until all payload bytes are consumed.
- The first packet carries PCR adaptation data; the last packet may carry stuffing to preserve 188-byte packet alignment.

## Dependencies

- Linux math64, printk/ratelimit, and integer APIs.
- Vidtv common bounded-write helpers, encoder ids, and TS structures/constants.
- MPEG TS/PES protocol assumptions from ISO/IEC 13818-1 and S302M private-stream handling.

## Integration Points

- `vidtv_mux_packetize_access_units()` calls this function for every access unit emitted by an encoder.
- `S302M` encoder ids force private stream id handling.
- TS continuity counters are owned by mux PID contexts and incremented here through TS helpers.

## Risks

- Pointer arithmetic advances `args->from` while writing; callers should not expect that field to remain unchanged after the call.
- Negative/oversized stuffing calculations are clamped, but malformed size combinations can still reduce payload space unexpectedly.
- PES length and packet stuffing are delicate; off-by-one errors produce TS packet misalignment or invalid PES headers.
- The warning-and-align behavior for unaligned starting offsets masks an upstream mux accounting problem while producing filler bytes.

## Test/Build Signals

- Build signal is successful linkage into `dvb-vidtv-bridge`.
- Runtime signals are no packet misalignment warnings, valid PES headers in TS analyzers, correct PTS values, and stable continuity counters for each elementary-stream PID.
