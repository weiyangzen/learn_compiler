# Research: sources/linux/drivers/soc/tegra/cbb/tegra-cbb.c

## Purpose
This file provides common helper code for Tegra Control Backbone error drivers. It centralizes diagnostic printing, debugfs exposure, IRQ discovery, and common registration sequencing.

## Important APIs/data structures
Public helpers include `tegra_cbb_print_err()`, `tegra_cbb_print_cache()`, `tegra_cbb_print_prot()`, `tegra_cbb_stall_enable()`, `tegra_cbb_fault_enable()`, `tegra_cbb_error_clear()`, `tegra_cbb_get_status()`, `tegra_cbb_get_irq()`, and `tegra_cbb_register()`. It operates on `struct tegra_cbb` and its `.ops` callback table.

## Control flow
SoC-specific drivers allocate and initialize a `struct tegra_cbb`, then call `tegra_cbb_register()`. Registration creates debugfs support when enabled, asks the implementation to register interrupts, calls its error-enable hook, and issues a system barrier. Debugfs reads call `cbb->ops->debugfs_show()`. IRQ discovery accepts either one secure IRQ or two IRQs with nonsecure first and secure second.

## Dependencies
The file depends on debugfs, seq_file, platform IRQ helpers, device logging, memory barriers, and Tegra CBB public structures from `<soc/tegra/tegra-cbb.h>`.

## Integration points
`tegra194-cbb.c` and `tegra234-cbb.c` use these helpers for shared output and driver registration. The debugfs file is named `tegra_cbb_err`.

## Risks
`tegra_cbb_err_debugfs_init()` uses a static root and creates only one debugfs file for the first registered CBB object, so SoC debugfs callbacks must iterate their global lists. `tegra_cbb_get_irq()` treats IRQ values `<= 0` as invalid.

## Test/build signals
Build with `CONFIG_SOC_TEGRA_CBB`. Runtime validation includes successful IRQ registration from SoC drivers, readable debugfs diagnostics when `CONFIG_DEBUG_FS` is enabled, and correct cache/protection string decoding in reported errors.
