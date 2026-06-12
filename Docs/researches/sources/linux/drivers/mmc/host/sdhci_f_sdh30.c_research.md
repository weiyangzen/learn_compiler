# Research: sources/linux/drivers/mmc/host/sdhci_f_sdh30.c

## Purpose

This file is the SDHCI platform driver for Fujitsu/Socionext F_SDH30 controllers. It uses the generic SDHCI platform layer and adds vendor register initialization, reset behavior, a soft voltage-switch sequence, optional command/data delay configuration, clock/reset management, OF/ACPI matching, and controller-specific quirks.

## Important APIs and Data Structures

- `struct f_sdhost_priv` stores interface/core clocks, optional shared reset control, the HS200 vendor bit, device pointer, and whether command/data delay should be enabled.
- `sdhci_f_sdh30_ops` supplies SDHCI callbacks for voltage switching, minimum clock, reset, generic clock setting, generic bus width, and generic UHS signaling.
- `sdhci_f_sdh30_pltfm_data` attaches the op table and quirks: no end attribute in NOP ADMA descriptors, inverted write protect, support single-block transfer mode, and tuning workaround.
- Probe uses `sdhci_pltfm_init()`, `mmc_of_parse()`, `sdhci_get_of_property()`, clocks named `iface` and `core`, optional reset control, and `sdhci_add_host()`.

## Control Flow

Probe allocates an SDHCI platform host with private data, records whether `fujitsu,cmd-dat-delay-select` is present, parses MMC OF settings, then for device-tree backed devices gets and enables interface/core clocks and deasserts optional reset. It initializes vendor AHB settings, toggles the eMMC reset bit in `F_SDH30_ESD_CONTROL`, checks SDHCI capabilities for 8-bit support to enable the vendor HS200 bit later, marks data-timeout-as-SDCLK if the timeout clock capability is absent, and registers the host with `sdhci_add_host()`.

The custom reset callback ensures the SDHCI clock register is nonzero before calling the generic `sdhci_reset()`. After reset it optionally enables `F_SDH30_CMD_DAT_DELAY` and forces card-present in `F_SDH30_TEST` for nonremovable media when the SDHCI present-state bit is not set.

The soft voltage switch waits briefly, manipulates `F_SDH30_IO_CONTROL2` bits to drive 1.8 V selection, optionally sets the vendor HS200 bit in `F_SDH30_ESD_CONTROL`, and disables command checking in `F_SDH30_TUNING_SETTING`. Remove delegates SDHCI platform removal and then asserts reset and disables clocks.

## Dependencies

This driver depends on the SDHCI platform framework, generic SDHCI helpers, clocks, reset controller framework, OF/ACPI matching, Linux property APIs, and vendor register definitions in `sdhci_f_sdh30.h`.

## Integration Points

- Integrates with MMC/SDHCI through `sdhci_pltfm_init()` and `sdhci_add_host()`.
- Consumes generic OF MMC properties through `mmc_of_parse()` and SDHCI properties through `sdhci_get_of_property()`.
- Uses `sdhci_pltfm_pmops` for platform PM.
- Compatible strings are `fujitsu,mb86s70-sdhci-3.0` and `socionext,f-sdh30-e51-mmc`; ACPI ID is `SCX0002`.

## Risks

Clock and reset cleanup is only executed on the OF path where those resources are populated; resource ordering must stay consistent with probe error labels. The reset callback writes a magic SDHCI clock value if the clock register is zero, so changes may affect hardware that depends on this workaround. Forced card insert for nonremovable devices can hide real card-detect problems. Voltage switching uses vendor-specific sequencing and delays; incorrect ordering can break UHS/HS200 operation. Timeout clock fallback changes timeout behavior when capabilities report zero.

## Test/Build Signals

Build requires the SDHCI platform layer and this driver with OF and/or ACPI enabled for matching. Runtime signals include successful clock/reset acquisition, host registration, and absence of reset/voltage-switch errors. Tests should cover probe/remove, nonremovable eMMC card detection, 1-bit/4-bit/8-bit modes, HS200 enablement, tuning workaround behavior, voltage switching, timeout behavior when timeout clock caps are zero, and suspend/resume through platform PM.
