# Research: sources/linux/tools/perf/util/hisi-ptt-decoder/hisi-ptt-pkt-decoder.h

## Purpose

`hisi-ptt-pkt-decoder.h` declares the HiSilicon PTT packet decoder interface and constants used to identify and size 4DW versus 8DW trace packets.

## Important APIs/Data Structures

Key constants are `HISI_PTT_8DW_CHECK_MASK`, `HISI_PTT_IS_8DW_PKT`, `HISI_PTT_MAX_SPACE_LEN`, and `HISI_PTT_FIELD_LENTH`. `enum hisi_ptt_pkt_type` names 4DW, 8DW, and max packet kinds. The header defines `hisi_ptt_pkt_size[]` with 16-byte 4DW packets and 32-byte 8DW packets, and declares `hisi_ptt_pkt_desc()`.

## Control Flow

This header has no runtime control flow. It supplies the packet type and size table used by `hisi-ptt.c` to classify buffers and by `hisi-ptt-pkt-decoder.c` to return the number of bytes consumed.

## Dependencies

The file includes standard `stddef.h` and `stdint.h`, and it relies on `GENMASK()` being available from an including translation unit or prior include context. In the current users, Linux bitops are included before this header.

## Integration Points

The public decoder function is consumed by the HiSilicon PTT AUX trace implementation. The packet size table is also consumed directly by `hisi-ptt.c` when rounding buffer lengths.

## Risks

Defining `static int hisi_ptt_pkt_size[]` in a header creates one mutable copy per translation unit; this is acceptable for internal perf code but would be cleaner as `static const`. The misspelled `HISI_PTT_FIELD_LENTH` is part of the local interface and should be changed only with all users. `GENMASK()` is not included directly here, so standalone include tests may fail unless the include order provides it.

## Test/Build Signals

Build checks should include both decoder and `hisi-ptt.c` users to catch include-order issues. Runtime signals include packet size selection matching the hardware packet formats and dump iteration consuming exactly 16 or 32 bytes per packet.
