# Research: sources/linux/drivers/mmc/host/sdhci-milbeaut.c

## Purpose

This file implements the platform SDHCI driver for Socionext/Fujitsu Milbeaut M10V SDHCI 3.0 controllers. It adapts the common SDHCI core to Milbeaut bridge registers, F_SDH30 vendor registers, clocking, reset ordering, and a soft 1.8 V voltage-switch sequence.

## Important APIs and Data Structures

- `struct f_sdhost_priv` stores the interface and core clocks, device pointer, and the `fujitsu,cmd-dat-delay-select` option.
- `sdhci_milbeaut_ops` supplies SDHCI callbacks for voltage switching, minimum clock, reset, clock, bus width, UHS signaling, and power.
- Milbeaut bridge registers include `MLB_SOFT_RESET`, `MLB_CR_SET`, `MLB_CDR_SET`, and `MLB_WP_CD_LED_SET`.
- F_SDH30 registers from `sdhci_f_sdh30.h` are used for IO voltage selection, tuning behavior, AHB setup, and command/data delay.

## Control Flow

Probe obtains the platform IRQ, allocates an `sdhci_host` with `sdhci_alloc_host()`, sets Milbeaut quirks, parses MMC DT properties, maps the controller registers, enables `iface` and `core` clocks, runs `sdhci_milbeaut_init()`, and finally calls `sdhci_add_host()`.

Initialization deasserts bridge reset, disables SDHCI clocks, asserts bridge reset, programs bridge timing fields from the core clock rate, deasserts reset again, and applies vendor initialization. The reset callback keeps the internal clock enabled around `sdhci_reset()`, reenables card clock, polls for clock stability, and reapplies command/data delay if configured.

The voltage-switch callback performs a software 1.8 V transition by toggling `F_SDH30_CRES_O_DN` and `F_SDH30_MSEL_O_1_8`, then disables command checking in the tuning setting.

Remove calls `sdhci_remove_host()`, disables both clocks, and clears driver data.

## Dependencies

The file depends on Linux platform, clock, property, OF, delay, and MMC/SDHCI infrastructure through `sdhci-pltfm.h` and `sdhci_f_sdh30.h`. It uses common helpers such as `mmc_of_parse()`, `sdhci_get_of_property()`, `devm_platform_ioremap_resource()`, `clk_prepare_enable()`, and `sdhci_add_host()`.

## Integration Points

The OF match table binds `socionext,milbeaut-m10v-sdhci-3.0`. Device tree must provide the controller resource, IRQ, and, for OF-backed devices, `iface` and `core` clocks. Optional property `fujitsu,cmd-dat-delay-select` changes reset and vendor-init programming. The driver integrates with SDHCI through `sdhci_ops`, not through `sdhci_pltfm_init()`.

## Risks

Several probe error paths return directly after `sdhci_alloc_host()` without freeing the host, so failed `mmc_of_parse()` or ioremap/clock acquisition can leak the allocation. Clock cleanup assumes OF path initialized both clocks; non-OF use would leave clock pointers unset but remove still disables them. Timing calculations clamp bridge fields, so unusual clock rates may produce legal but suboptimal timeouts. The reset path blocks up to 10 ms while holding SDHCI reset sequencing expectations.

## Test and Build Signals

There is no in-file self-test. Build coverage requires this driver to compile with the F_SDH30 header and SDHCI platform support. Runtime signals are kernel logs from internal-clock stabilization failures and `sdhci_dumpregs()` in reset. Device-tree coverage should validate the compatible string, clock names, IRQ, and optional delay property.
