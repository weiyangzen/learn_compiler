# Research: sources/linux/drivers/media/test-drivers/vidtv/vidtv_pes.h

## Purpose

This header defines MPEG PES structures and argument blocks used to wrap one encoder access unit in PES headers and split it into MPEG-TS packets.

## Important APIs/Data Structures

- `PES_MAX_LEN` and `PES_START_CODE_PREFIX` encode PES packet constraints and start-code prefix.
- Packed structs model optional PTS-only, PTS/DTS, optional PES header, and base PES header fields.
- `struct pes_header_write_args` carries data needed to write the PES header.
- `struct pes_ts_header_write_args` carries data needed to write each TS header/adaptation field.
- `struct pes_write_args` is the public packetizer input for one access unit.
- `vidtv_pes_write_into()` is the public function.

## Control Flow

- The mux fills `pes_write_args` from encoder access-unit metadata and per-PID continuity state.
- `vidtv_pes_write_into()` writes a PES header once, then emits one or more TS packets containing the access-unit payload plus optional PCR and stuffing.
- The return value is bytes written to the destination buffer, including TS/PES headers and stuffing.

## Dependencies

- Linux integer types.
- `vidtv_common.h` for bounded write helpers.
- Implementation depends on encoder ids and TS protocol structures.

## Integration Points

- `vidtv_mux.c` calls `vidtv_pes_write_into()` for each access unit produced by channel encoders.
- `vidtv_encoder.h` supplies encoder id, stream id, PID, PTS/DTS, and payload metadata.
- `vidtv_ts.h` supplies TS packet constants and continuity-counter helpers in the implementation.

## Risks

- Protocol fields are packed and big-endian; any layout or conversion error breaks decoder parsing.
- Stuffing and PCR sizing must keep every TS packet exactly 188 bytes.
- `PES_MAX_LEN` is documented but the writer depends on caller-provided access-unit lengths; large video-like payloads need careful length handling.

## Test/Build Signals

- Compile signal is clean inclusion by PES implementation and mux.
- Runtime signal is analyzer-visible PES packets with correct start codes, stream ids, PTS values, continuity counters, PCR/adaptation fields, and TS packet alignment.
