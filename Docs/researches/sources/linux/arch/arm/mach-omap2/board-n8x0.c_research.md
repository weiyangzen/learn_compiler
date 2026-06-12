# Research: sources/linux/arch/arm/mach-omap2/board-n8x0.c

## Purpose
Contains legacy platform-data board support for Nokia N800/N810/N810 WiMAX systems, including board revision detection, USB TUSB6010 setup, MMC/Menelaus integration, SPI device registration, and late GPIO lookup-table setup.

## Important APIs/data structures
- `board_caps` plus helpers `board_is_n800()`, `board_is_n810()`, `board_is_n810_wimax()`.
- `board_check_revision()` using DT compatible strings.
- USB support objects `musb_config`, `tusb_data`, GPIO lookup tables, and `n8x0_usb_init()`.
- Extensive MMC support: `mmc1_data`, Menelaus power helpers, cover-state callbacks, and lookup tables for slot GPIOs.
- `n8x0_menelaus_platform_data` and `n8x0_menelaus_late_init()`.
- `n8x0_late_initcall()` and `n8x0_legacy_init()`.

## Control flow
`n8x0_legacy_init()` identifies the board, registers SPI board info, and returns MMC platform data. Later, `n8x0_late_initcall()` initializes MMC, USB, and audio GPIO lookup tables if a recognized board was found. MMC handling includes Menelaus-based voltage programming, slot configuration, cover-detect callback registration, and board-specific behavior for N810 internal eMMC. Optional USB setup adds GPIO lookup tables and configures the external TUSB6010 MUSB interface.

## Dependencies
Depends on many legacy subsystems: Menelaus MFD APIs, OMAP MMC platform-data hooks, SPI board-info registration, TUSB6010 helper code, GPIO lookup tables, and DT machine compatibility helpers.

## Integration points
Acts as the legacy pdata bridge for N8x0 boards, filling in subsystem-specific platform data and late-init side effects that generic DT board code does not cover. It ties together MMC, USB, audio, and SPI expectations for those boards.

## Risks
This is highly board-specific code with many legacy assumptions, conditional compilation paths, and hardware quirks. Menelaus power sequencing and slot muxing are complex, and some logic depends on board revision being detected correctly very early. Because it mixes late init with returned platform data, ordering matters.

## Test/build signals
Build depends on `CONFIG_MACH_NOKIA_N8X0` and optional USB/MMC/MENELAUS symbols. Runtime signals include `Unknown board` errors, successful TUSB setup logs, MMC slot cover notifications, and correct internal/external slot behavior across N800 and N810 variants.
