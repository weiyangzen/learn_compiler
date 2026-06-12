# Research: sources/linux/tools/perf/util/hisi-ptt-decoder/hisi-ptt-pkt-decoder.c

## Purpose

`hisi-ptt-pkt-decoder.c` prints decoded HiSilicon PCIe Trace and Tuning packet fields for perf AUX trace dumps. It understands the 4DW and 8DW packet layouts documented in the file comments and emits colorized field descriptions.

## Important APIs/Data Structures

The exported function is `hisi_ptt_pkt_desc(const unsigned char *buf, int pos, enum hisi_ptt_pkt_type type)`, which prints one packet at `pos` and returns that packet's byte length.

Important local structures are the 8DW and 4DW field enums, field-name arrays, and `union hisi_ptt_4dw`, whose bitfields decode DW0 into format, type, T9, T8, TH, SO, length, and time fields. The packet sizes and type enum are declared in the companion header.

## Control Flow

For 8DW packets, `hisi_ptt_pkt_desc()` calls `hisi_ptt_8dw_kpt_desc()`, which iterates eight 32-bit words, skips the check/reserved word and another reserved word, and prints the prefix, header DWs, and time. For 4DW packets, it calls `hisi_ptt_4dw_kpt_desc()`, which prints decoded DW0 fields and then prints header DW1 through DW3.

Printing is centralized in `hisi_ptt_print_pkt()` for generic 32-bit fields and `hisi_ptt_4dw_print_dw0()` for bitfield decoding.

## Dependencies

The decoder depends on standard C I/O/string/endian headers, Linux bitops, perf color helpers from `../color.h`, and packet constants from `hisi-ptt-pkt-decoder.h`.

## Integration Points

`hisi-ptt.c` calls `hisi_ptt_pkt_desc()` when `dump_trace` is enabled for HiSilicon PTT AUX trace data. The return value advances the dump cursor and controls how much of the AUX buffer is consumed per packet.

## Risks

The code casts byte buffers to `uint32_t *` and uses C bitfields, so unaligned access and bitfield layout assumptions are architecture-sensitive. The function assumes callers provide a buffer large enough for the selected packet type; bounds checking is done by the caller's rounded length rather than inside the decoder. The function names use `kpt` rather than `pkt`, which is harmless but can impede searches.

## Test/Build Signals

Build signals include successful compilation of the decoder object and linkage from `hisi-ptt.c`. Runtime signals include `perf report --dump-raw-trace` or equivalent dump output for both 4DW and 8DW packets, correct byte offsets, correct field labels, and no out-of-bounds reads on truncated AUX buffers after caller rounding.
