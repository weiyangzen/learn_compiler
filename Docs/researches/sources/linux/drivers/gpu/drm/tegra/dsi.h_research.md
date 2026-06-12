# Research: sources/linux/drivers/gpu/drm/tegra/dsi.h

## Purpose

`dsi.h` defines the Tegra MIPI DSI controller register map, bit fields, timing helper macro, and hardware pixel-format enum used by `dsi.c` to program DSI video, command, host-transfer, PHY, timeout, pad, and ganged-mode behavior.

## Important APIs and Data Structures

- Register macros cover syncpoints, context switch, read/write data FIFOs, power, interrupt, host control, DSI control, packet sequencing, packet lengths, PHY timing, BTA timing, timeouts, pad control, ganged mode, raw byte count, and ultra-low-power control.
- Bitfield macros encode host FIFO/CRC reset, trigger source, raw/HS mode, BTA, checksum/ECC, DSI channel/format/lanes/source, video/host enable, status flags, timing fields, timeout/tally fields, pad pull-down/drive/slew/pre-emphasis fields, and ganged-mode enable.
- `DSI_TIMING_FIELD()` converts timing values and byte-clock periods into hardware timing fields with the register-specific increment adjustment.
- `enum tegra_dsi_format` maps MIPI pixel formats to the `DSI_CONTROL_FORMAT` field values.

## Control Flow

The header is used by `dsi.c` in several major sequences: PHY timing programming writes `DSI_PHY_TIMING_*` and `DSI_BTA_TIMING`; encoder enable writes `DSI_CONTROL`, packet sequence and length registers, timeout registers, pad control, and power control; host transfer writes `DSI_WR_DATA`, `DSI_HOST_CONTROL`, `DSI_TRIGGER`, and reads `DSI_RD_DATA`/`DSI_STATUS`; disable and reset manipulate `DSI_POWER_CONTROL`, `DSI_CONTROL`, and ganged-mode registers.

## Dependencies

The header has no explicit includes, but `DSI_TIMING_FIELD()` depends on `DIV_ROUND_CLOSEST()` being available in the including C file. Register offsets are word offsets for the `offset << 2` MMIO accessors in `dsi.c`.

## Integration Points

- Included by `dsi.c` for all DSI register programming and debugfs register listing.
- The hardware format enum integrates the generic MIPI DSI pixel format selected by panel drivers with Tegra-specific `DSI_CONTROL_FORMAT` values.
- Timing and packet macros connect Linux MIPI D-PHY/MIPI DSI abstractions to Tegra register encoding.

## Risks

- Word-offset register constants are unsafe with byte-addressed accessors.
- Timing conversion masks fields to 8 bits; out-of-range timing derived from unusual bit clocks could silently wrap after conversion.
- Packet sequence and length registers are low-level protocol controls; wrong bit values can produce invalid DSI packets or panel hangs.
- The enum only covers RGB565, RGB666 packed/non-packed, and RGB888 formats supported in `dsi.c`; adding formats requires synchronized changes in both files.

## Test and Build Signals

Compilation of `dsi.c` validates macro use and enum coverage. Runtime validation comes from successful panel enable, working DCS/generic transfers, correct debugfs register dumps, absence of DSI underflow/overflow/status errors, and stable operation in video, command, and ganged modes.
