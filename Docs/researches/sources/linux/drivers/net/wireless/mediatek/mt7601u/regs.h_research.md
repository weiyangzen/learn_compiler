# Research: sources/linux/drivers/net/wireless/mediatek/mt7601u/regs.h

## Purpose
This header maps MT7601U hardware register addresses and bit fields for ASIC control, USB DMA, WPDMA, PBF/FCE, MAC, BBP, RF, EDCA, protection, statistics, WCID/key tables, beacon memory, and cipher modes.

## Important APIs/data structures
- Register address macros such as `MT_ASIC_VERSION`, `MT_USB_DMA_CFG`, `MT_MAC_SYS_CTRL`, `MT_BBP_CSR_CFG`, `MT_RF_CSR_CFG`, and `MT_TX_STAT_FIFO`.
- Bit-field macros use `BIT()` and `GENMASK()` and are consumed with `FIELD_PREP()`/`FIELD_GET()`.
- Address helper macros include `MT_BBP(type, n)`, `MT_WCID_ADDR(n)`, `MT_WCID_KEY(n)`, `MT_SKEY(...)`, and `MT_TX_AGG_CNT(id)`.
- `enum mt76_cipher_type` maps driver cipher modes to hardware key table values.

## Control flow
The file has no executable control flow. Its constants determine control flow in source files by defining poll conditions, state bits, descriptor fields, interrupt masks, queue IDs, and table addresses.

## Dependencies
It depends only on Linux bit operation helpers. It is included by `mt7601u.h` and thereby reaches nearly every MT7601U source file.

## Integration points
USB register access, MCU firmware setup, PHY RF/BBP access, TX status parsing, MAC configuration, DMA setup, security key programming, and statistics collection all integrate through these constants. Correct field definitions are required for `FIELD_GET()` and `FIELD_PREP()` calls across the driver.

## Risks
Incorrect masks or addresses can produce silent hardware misconfiguration. Some comments mention MT76x0/MT76x2 overlap, so reusing constants across chips requires care. The register map is ABI-like hardware knowledge; refactoring names should not alter numeric values.

## Test/build signals
Compile-time signals include valid use of bitfield macros and no duplicate enum conflicts. Runtime signals are broad: correct probe ASIC revision reads, USB DMA enablement, BBP/RF access, TX status parsing, and key table operation all validate subsets of this header.
