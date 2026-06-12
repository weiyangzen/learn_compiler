# Research: sources/linux/drivers/net/wireless/mediatek/mt76/mt7615/regs.h

## Purpose
`regs.h` is the register map and bitfield contract for the MT7615/MT7663/MT7622 driver family. It maps logical hardware blocks through `dev->reg_map`, defines WPDMA/HIF/MCU interrupt registers, MAC/PHY/WTBL/MIB/EFUSE/UDMA/LED register offsets, and supplies bit masks used throughout probe, TX/RX, PM, reset, testmode, and firmware loading.

## Important APIs/Data Structures
- `enum mt7615_reg_base` indexes all chip-dependent base addresses used by register maps in `mmio.c` and `usb_sdio.c`.
- Register macros such as `MT_HIF()`, `MT_WF_CFG()`, `MT_WTBL_OFF()`, `MT_WF_MIB()`, and `MT_DMA_SHDL()` combine `dev->reg_map` bases with offsets.
- HIF/WPDMA definitions cover interrupt source/mask, RX/TX done bits, DMA global config, PDMA busy/sleep protection, ring controls, MCU command/error bits, and memory range errors.
- WTBL definitions cover update commands, rate update registers, rate fields, TSF registers, and key fields.
- PHY/MAC/MIB definitions cover RX filter controls, aggregation, timing, DMA RX controls, counters, antenna switch, RF interface, and testmode-relevant registers.
- EFUSE, UDMA, LED, and MT7622 infracfg definitions support EEPROM reads, USB DMA scheduler setup, LED callbacks, and platform wake.

## Control Flow
The file is declarative. Runtime code selects a `reg_map`, then uses these macros in register reads/writes. Logical addresses above the direct MMIO range can be remapped by bus-specific code before reaching the physical transport.

## Dependencies
- Assumes a local variable named `dev` points to `struct mt7615_dev *` for many macros.
- Uses Linux `BIT`, `GENMASK`, and `FIELD_PREP`/`FIELD_GET` conventions through included kernel headers.
- Consumed by all listed MT7615 transport, MCU, reset, and testmode files.

## Integration Points
- Register maps in `mmio.c` and `usb_sdio.c` must provide every base used here for the target transport.
- `pci.c`, `sdio_mcu.c`, `usb_mcu.c`, and `usb_sdio.c` use firmware/PM/UDMA readiness registers.
- `pci_mac.c` uses WPDMA and MCU reset event definitions.
- `testmode.c` uses RF interface and antenna switch registers.

## Risks
- Many macros depend on `dev` being in scope, which can hide bugs during refactors.
- A wrong base index or offset can silently target a different hardware block.
- Some bit names overlap by chip variant, such as MT7615 versus MT7663 MCU/firmware-state fields; callers must use the right mask.
- Register definitions are hardware ABI and should not be "cleaned up" without datasheet confirmation.

## Test/Build Signals
- Build errors surface missing `dev` context, undefined masks, or bad macro use.
- Runtime signals include probe revision reads, successful firmware polling, interrupt delivery, WTBL updates, MIB counter changes, LED behavior, and testmode antenna/RF changes.
