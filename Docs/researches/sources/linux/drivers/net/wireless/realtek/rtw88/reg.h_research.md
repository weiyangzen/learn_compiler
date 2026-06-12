# Research: sources/linux/drivers/net/wireless/realtek/rtw88/reg.h

## Purpose

`reg.h` is the shared register map for the `rtw88` Realtek wireless driver. It gives chip implementation files stable names for MAC, baseband, RF, firmware, DMA, power, coexistence, and USB/SDIO/PCI control registers, plus bit masks and field helpers used to compose register values. The file has no executable code; it is the low-level hardware vocabulary used by the rest of the driver.

## Important APIs/Data Structures

- `REG_*` macros define absolute register offsets across system control, efuse, firmware download, DMA queues, beacon control, EDCA, RX/TX filtering, baseband, RF, LTE coexistence, and host interface blocks.
- `BIT_*`, `BITS_*`, and `*_MASK` macros define single-bit enables, bit ranges, and composite masks using kernel helpers such as `BIT()`, `GENMASK()`, `MASKBYTE*`, `MASKWORD*`, and `MASKDWORD`.
- Field helpers such as `BIT_RQPN_HPQ(x)`, `BIT_TXDMA_*_MAP(x)`, `BIT_SET_RXPSF_*`, `BIT_GET_*`, and firmware-ready masks provide repeatable field packing/unpacking for code that writes masked register fields.
- RF register aliases such as `RF_CFGCH`, `RF_T_METER`, `RF_LUTWE`, `RF_LUTDBG`, and LTE indirect registers are consumed by chip calibration and coexistence code.

## Control Flow

There is no runtime control flow in this header. Its macros are expanded by callers when they perform MMIO or RF accesses through helpers such as `rtw_read8()`, `rtw_write32_mask()`, `rtw_read_rf()`, and `rtw_write_rf()`. Control flow is therefore indirect: chip code chooses a sequence, and `reg.h` supplies the addresses and masks that make each step meaningful.

## Dependencies

The header assumes Linux kernel bit helpers and `rtw88` mask conventions are available from including files. It does not include those headers itself. Many symbols are intentionally generic across chips, while several are chip- or generation-specific, for example `_V1` names, 8814A-specific system config, later RX packet filter registers, and USB3/USB2 PHY register definitions.

## Integration Points

Chip files such as `rtw8703b.c` and `rtw8723d.c` use this file for power-on sequencing, RF channel changes, IQK calibration, thermal power tracking, beacon/aggregation setup, coexistence, and PHY status configuration. Table files initialize registers by numeric offsets, while procedural chip code uses these names for readability and safer masked updates. Bus wrappers do not usually touch these macros directly; they pass control to common PCI/SDIO/USB code and chip ops that do.

## Risks

- A wrong offset or mask can silently program the wrong hardware block, causing bring-up failures, regulatory mistakes, hangs, or unstable RF behavior.
- Duplicate or aliased definitions, such as reused offsets for legacy and newer names, require callers to understand context before changing names or masks.
- Macros that build fields do not validate input ranges; out-of-range values are truncated by masks.
- Since this is shared hardware vocabulary, changes have broad blast radius across many chips, not just 8703B/8723D.

## Test/Build Signals

Compile coverage is the primary signal: missing macros or syntax errors break all C files that include the header. Runtime validation comes from driver probe, firmware download, channel switching, scan/connect, suspend/resume, coexistence, and RF calibration behavior on supported hardware. No standalone unit tests are visible in this file.
