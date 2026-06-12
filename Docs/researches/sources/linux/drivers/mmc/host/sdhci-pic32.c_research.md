# Research: sources/linux/drivers/mmc/host/sdhci-pic32.c

## Purpose
Platform SDHCI driver for Microchip PIC32 controllers. It wraps the generic SDHCI platform helper with PIC32 clock management, bus-width errata handling, shared-bus selection, DMA platform setup, and fixed write-protect behavior.

## Important APIs/Data Structures
- `struct pic32_sdhci_priv` stores the platform device plus `sys_clk` and `base_clk`.
- `pic32_sdhci_get_max_clock()` reports the base clock rate.
- `pic32_sdhci_set_bus_width()` programs SDHCI bus width while forcing card-detect select/test bits for an erratum workaround.
- `pic32_sdhci_get_ro()` always reports writable because hardware write-protect is unstable.
- `pic32_sdhci_shared_bus()` selects the first shared clock and interrupt pins when the capability register reports a shared-bus slot.
- `pic32_sdhci_probe()` and `pic32_sdhci_remove()` manage platform setup and teardown.

## Control Flow
Probe calls `sdhci_pltfm_init()` with PIC32 platform data and allocates private state. Optional platform DMA setup is invoked first. The driver then gets and enables `sys_clk` and `base_clk`, parses MMC device-tree data, applies shared-bus configuration if needed, and registers the SDHCI host. Remove checks whether the controller appears dead through `SDHCI_INT_STATUS`, removes the host, and disables both clocks.

## Dependencies
- Depends on `sdhci-pltfm.c` for host allocation, resource mapping, IRQ lookup, and common platform fields.
- Uses Linux clock, platform data, OF, MMIO, and MMC host APIs.
- Optional `struct pic32_sdhci_platform_data` supplies `setup_dma()`.

## Integration Points
- Matches `microchip,pic32mzda-sdhci` in device tree.
- Supplies `sdhci_pic32_pdata` with `SDHCI_QUIRK_NO_HISPD_BIT` and `SDHCI_QUIRK2_NO_1_8_V`.
- Uses generic SDHCI operations for clock, reset, and UHS signaling, with PIC32-specific max-clock, bus-width, and write-protect hooks.

## Risks
- The error path after `base_clk` acquisition uses a shared `err_base_clk` label, so clock-disable ordering must match which clocks were actually enabled.
- Shared-bus programming assumes the first available clock/IRQ pin is the intended route.
- Always returning not write-protected avoids unstable hardware but ignores real card write-protect state.
- No explicit PM callbacks are implemented in this file.

## Test/Build Signals
- Build signals include successful compilation with `linux/platform_data/sdhci-pic32.h` and SDHCI platform helpers.
- Runtime probe should log successful host addition, expose the expected max clock, and support card I/O with the forced card-detect control bits.
- Shared-bus boards should verify card detect and interrupt routing after probe.
