# Research: sources/linux/drivers/net/ethernet/broadcom/bnx2x/bnx2x_dump.h

## Purpose

This header is the static register-dump map for `bnx2x` ethtool diagnostics. It defines the dump header format, chip/path/preset masks, paged-register metadata, register ranges, idle-check register ranges, CAM/windowed register descriptors, and per-chip/per-preset dump lengths consumed by `bnx2x_ethtool.c`.

## Important APIs/Data Structures

- `struct dump_header` is written at the front of ethtool dump buffers. It records header size in dwords, dump version, selected preset, and metadata containing chip and path bits.
- `BNX2X_DUMP_VERSION` identifies the dump table format as `0x61111111`.
- Chip and path masks include `DUMP_CHIP_E1`, `DUMP_CHIP_E1H`, `DUMP_CHIP_E2`, `DUMP_CHIP_E3A0`, `DUMP_CHIP_E3B0`, `DUMP_PATH_0`, and `DUMP_PATH_1`.
- `struct reg_addr` describes a contiguous register range with base address, dword count, chip mask, and preset mask.
- `struct wreg_addr` describes windowed/CAM-style ranges that require reading extra registers for each base entry.
- `page_vals_e2`, `page_write_regs_e2`, `page_read_regs_e2`, and their E3 equivalents describe paged memory reads where the driver writes a selector before reading a large range.
- `reg_addrs` is the primary register map used for full and preset dumps; `idle_reg_addrs` is read before the regular map for idle-check relevant registers.
- `wreg_addr_e1`, `wreg_addr_e1h`, `wreg_addr_e2`, `wreg_addr_e3`, and `wreg_addr_e3b0` describe chip-specific CAM/windowed dump regions.
- `dump_num_registers[NUM_CHIPS][NUM_PRESETS]` gives expected dword counts per chip and preset, used to size ethtool dump buffers.

## Control Flow

- This file contains no executable functions, but its tables drive the register-dump control flow in `bnx2x_ethtool.c`.
- Dump sizing first indexes `dump_num_registers` by chip type and preset number. The ethtool path multiplies the dword count by four and adds `sizeof(struct dump_header)`.
- Dump collection writes a `dump_header`, then iterates idle registers, regular register ranges, chip-specific windowed registers, and E2/E3 paged registers whose preset masks include the selected preset.
- Full dumps iterate all presets except the presets that the implementation labels as IOR-skipped.
- Paged-register collection writes selector values from `page_vals_*` to addresses from `page_write_regs_*`, then reads the ranges from `page_read_regs_*`.

## Dependencies

- The header assumes kernel integer types such as `u32` and the `ARRAY_SIZE` macro are available from the including C file's headers.
- It is included by `bnx2x_ethtool.c`, which supplies chip predicates, register accessors, preset filtering, and ethtool glue.
- Register addresses and sizes are hardware-specific constants encoded directly in the table; no symbolic register names are used for most entries.
- The correctness of `dump_num_registers` depends on matching the register tables, chip masks, preset masks, CAM descriptors, and paged-register metadata.

## Integration Points

- `bnx2x_get_regs_len`, `bnx2x_get_regs`, `bnx2x_get_dump_flag`, and `bnx2x_get_dump_data` consume these tables for `ethtool -d` and netlink dump operations.
- Dump consumers outside the driver interpret the leading `dump_header` using `BNX2X_DUMP_VERSION`, chip/path metadata, and preset ID.
- Chip-specific dump routing in `bnx2x_ethtool.c` relies on the masks in each table entry to avoid reading registers that are absent on a given device generation.
- Diagnostic tooling relies on stable preset numbering (`NUM_PRESETS` is 13) and expected buffer sizes from `dump_num_registers`.

## Risks

- The table is large and hand-maintained. If a range, mask, or count is wrong, dumps can be undersized, oversized, incomplete, or can read unsupported hardware addresses.
- Reading never-written or unsupported registers may cause harmless GRC timeouts; the ethtool code disables parity attentions around dump reads to reduce false alarms.
- `dump_num_registers` must stay synchronized with table changes. A mismatch can cause callers to allocate the wrong buffer length.
- Paged register entries require correct write selector addresses and read ranges. Any selector mistake can dump the wrong memory page.
- The file defines large `static const` arrays in a header, so including it from more than one C file would duplicate data in each translation unit.

## Test/Build Signals

- Build signal: `bnx2x_ethtool.c` must compile with this header and resolve `ARRAY_SIZE`, `u32`, and the dump table symbols.
- Dump-length signal: for each supported chip family and preset, `__bnx2x_get_preset_regs_len` should return the matching `dump_num_registers` entry and ethtool should allocate enough bytes for the header plus data.
- Runtime signal: `get_regs` and `get_dump_data` should complete while the interface is running and should restore parity handling afterward.
- Compatibility signal: diagnostic tools should accept `BNX2X_DUMP_VERSION`, decode chip/path metadata, and parse all 13 presets.
