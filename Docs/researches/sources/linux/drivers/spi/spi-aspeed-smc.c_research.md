# Research: sources/linux/drivers/spi/spi-aspeed-smc.c

## Purpose
`spi-aspeed-smc.c` drives ASPEED FMC/SPI static memory controllers used primarily for SPI NOR access. It combines generic SPI user-mode transfers with `spi_mem` operations, AHB direct mappings, per-chip-select decode windows, and read timing calibration across AST2400/2500/2600/2700 variants.

## Important APIs and Data Structures
- `struct aspeed_spi` stores SoC data, controller registers, AHB window base/size, clock, chip count, and per-CS `struct aspeed_spi_chip`.
- `struct aspeed_spi_chip` stores CS number, control register address, AHB mapping, window size, cached control values, calibrated clock, and a force-user-mode flag.
- `struct aspeed_spi_data` provides per-SoC limits and callbacks for segment encoding, window adjustment, clock dividers, and calibration.
- `aspeed_spi_mem_ops` implements `supports_op`, `exec_op`, `get_name`, `dirmap_create`, and `dirmap_read`.
- User-mode SPI callbacks are `aspeed_spi_user_prepare_msg()`, `aspeed_spi_user_transfer()`, and `aspeed_spi_user_unprepare_msg()`.

## Control Flow
Probe selects SoC data from OF match data, allocates the SPI host, maps controller registers and the AHB memory resource, enables the clock, configures host callbacks and mode bits, computes default decode windows, and registers the controller.

Setup initializes per-CS register pointers, optionally marks the chip as SPI type, enables write access, and seeds user-mode control values. `spi_mem` operations validate bus widths and address/dummy limits, build a control word with opcode, address mode, dummy cycles, and data IO width, then execute through user mode for register-like or addressed transfers. Direct-map creation adjusts the chip-select AHB window, programs read defaults, sets 3-byte or 4-byte address mode, and runs calibration. Direct-map reads use `memcpy_fromio()` when the requested range fits the mapped window; otherwise they fall back to user-mode reads.

Window management assigns or trims AHB decode ranges per CS using SoC-specific segment encoders. Calibration reads a low-speed golden buffer, rejects uniform data, then searches clock divider/timing settings for stable reads; AST2600/2700 use a two-dimensional delay search.

## Dependencies
- SPI core and `spi-mem` APIs.
- Platform, OF, clock, MMIO, and resource mapping APIs.
- Device-tree compatible strings for AST2400/2500/2600/2700 FMC and SPI controllers.
- A second memory resource is required for the AHB flash window.

## Integration Points
- Built through `CONFIG_SPI_ASPEED_SMC` as `spi-aspeed-smc.o`.
- Integrates with SPI NOR through `spi_mem` exec and dirmap operations.
- Supports dual mode generally and quad mode on SoCs whose data table sets `mode_bits`.
- Per-CS direct mappings are visible as AHB windows and may be remapped when a dirmap is created.
- Optional off-normal full-duplex behavior is present for AST2700 user transfers, limited to single-IO mode.

## Risks
- Window trimming can force user mode on a chip-select, affecting direct-map performance and debug behavior.
- Calibration depends on sufficiently varied flash contents; uniform regions force low-speed/default timing.
- Address mode updates temporarily alter shared CE control state and must be restored correctly after exec operations.
- `aspeed_spi_user_transfer_tx()` reports an unsupported full-duplex multi-IO case but returns void, leaving higher layers without an explicit transfer error.
- Window adjustment comments note limitations around aligning mappings to flash size because the driver lacks full flash-size knowledge.

## Test and Build Signals
- Build signal: `CONFIG_SPI_ASPEED_SMC` selects `spi-aspeed-smc.o`.
- Probe requires controller MMIO, AHB memory resource, an enabled clock, and child nodes for available chip-selects.
- Tests should cover `spi_mem` read/write register ops, 3-byte and 4-byte addressed reads, dirmap create/read across window boundaries, dual/quad reads on supported SoCs, calibration fallback, multiple chip-select window layout, and AST2700 full-duplex single-IO user transfers.
