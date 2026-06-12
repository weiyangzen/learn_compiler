# Research: sources/linux/drivers/mtd/nand/Kconfig

## Purpose

This Kconfig file defines the top-level NAND menu and ECC-engine configuration options for the MTD NAND subsystem. It also includes OneNAND, raw NAND, and SPI-NAND submenus.

## Important APIs/Data Structures

- `menu "NAND"` groups all NAND-related configuration.
- `config MTD_NAND_CORE` is the tristate core symbol selected by ECC support and used by the Makefile to build `nandcore.o`.
- `source "drivers/mtd/nand/onenand/Kconfig"`, `raw/Kconfig`, and `spi/Kconfig` pull in NAND family-specific options.
- `config MTD_NAND_ECC` is the common boolean selected by concrete ECC engines.
- Concrete ECC symbols include `MTD_NAND_ECC_SW_HAMMING`, `MTD_NAND_ECC_SW_HAMMING_SMC`, `MTD_NAND_ECC_SW_BCH`, `MTD_NAND_ECC_MXIC`, `MTD_NAND_ECC_MEDIATEK`, and `MTD_NAND_ECC_REALTEK`.

## Control Flow

- Enabling a raw, SPI, or OneNAND driver happens in the sourced submenus.
- Enabling a software or hardware ECC engine selects `MTD_NAND_ECC`, which selects `MTD_NAND_CORE`.
- Hamming software ECC defaults to enabled when `MTD_RAW_NAND` is enabled.
- BCH software ECC selects the generic `BCH` library.
- Hardware ECC engines add platform constraints: Macronix requires `HAS_IOMEM`, MediaTek requires `HAS_IOMEM` and `ARCH_MEDIATEK || COMPILE_TEST`, and Realtek requires `HAS_IOMEM`, `HAS_DMA`, and `MACH_REALTEK_RTL || COMPILE_TEST`.

## Dependencies

- Depends on broader MTD symbols and on architecture capability symbols such as `HAS_IOMEM`, `HAS_DMA`, `ARCH_MEDIATEK`, and `MACH_REALTEK_RTL`.
- Sourced Kconfig files define the concrete NAND controller/device drivers.
- The Makefile consumes these symbols to select object files.

## Integration Points

- Device-tree-selected ECC engines still require the matching Kconfig symbol to be enabled.
- `MTD_NAND_ECC_SW_HAMMING_SMC` changes byte ordering for SmartMedia-compatible software Hamming ECC.
- `COMPILE_TEST` broadens hardware ECC build coverage beyond native platforms.

## Risks

- `MTD_NAND_ECC` is not user-visible; concrete engines must select it or generic ECC code will not be built.
- Disabling software Hamming can break older raw NAND users that rely on the default one-bit ECC path.
- Hardware ECC symbols may compile on `COMPILE_TEST` but still require real MMIO, DMA, clock, or platform resources at runtime.

## Test/Build Signals

- Build signal: enabling each ECC symbol should pull in the matching object listed in `drivers/mtd/nand/Makefile`.
- Configuration signal: `MTD_NAND_ECC_SW_BCH=y` should also enable `BCH`.
- Coverage signal: `COMPILE_TEST` builds for MediaTek and Realtek ECC are useful sanity checks even without target hardware.
