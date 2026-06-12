# Research: sources/linux/drivers/mmc/host/sdhci-esdhc.h

## Purpose
`sdhci-esdhc.h` centralizes shared Freescale/NXP eSDHC register definitions and default SDHCI quirks used by eSDHC platform drivers. It is a hardware register contract header rather than a standalone driver.

## Important APIs and Data Structures
- `ESDHC_DEFAULT_QUIRKS` combines common SDHCI quirks for Freescale eSDHC: forced 2048 block size, 32-bit DMA address, no busy IRQ, data timeout using SD clock, PIO delay requirement, and no high-speed bit.
- Register offsets cover present state, protocol control, system control, system control 2, capabilities, tuning block control/status/pointers, SD clock/timing control, DLL config/status, and DMA system control.
- Bit definitions cover voltage select, 4-bit/8-bit bus width, clock masks and gates, sample clock selection, tuning block modes, HS400 mode/window adjustment, loopback/command clock control, DLL enable/reset/lock bits, peripheral clock select, async FIFO flush, and DMA snoop.

## Control Flow
There is no runtime control flow in this header. Including drivers use the constants to implement register access, clock setup, bus-width changes, tuning, DLL configuration, HS400 support, and DMA control.

## Dependencies
The header assumes SDHCI quirk macros are already visible to the including translation unit, normally through `sdhci-pltfm.h` or `sdhci.h`. It is included by the i.MX eSDHC and ColdFire eSDHC drivers in this work item.

## Integration Points
- `sdhci-esdhc-imx.c` uses these definitions for clock control, bus width, tuning block, DLL, and shared quirks.
- `sdhci-esdhc-mcf.c` uses shared quirks, protocol/system control definitions, bus-width masks, and clock divisors.
- The constants encode the bridge between SDHCI core abstractions and Freescale-specific register placement.

## Risks
- Any change to a shared mask or offset affects multiple eSDHC drivers and can silently break platform-specific accessors.
- `ESDHC_DEFAULT_QUIRKS` is broad; applying it to hardware that fixed one of these behaviors can unnecessarily disable features.
- Some register names overlap SDHCI-standard offsets but have Freescale-specific semantics, so misuse in a generic SDHCI path can be confusing.

## Test and Build Signals
- Build signal is successful compilation of eSDHC drivers that include this header.
- Runtime validation is indirect: i.MX and ColdFire clocking, bus-width selection, timeout behavior, tuning, DLL lock, and DMA operation must continue to work.
- Regression checks should compile all users and exercise both `sdhci-esdhc-imx.c` and `sdhci-esdhc-mcf.c` after any header change.
