# Research: sources/linux/drivers/misc/cardreader/rtsx_pcr.h

## Purpose
This header provides shared declarations and constants for the Realtek PCIe card-reader controller and its chip-variant files. It exposes variant initializer prototypes, generic OCP/LTR helpers, PHY helper prototypes, clock-divider bounds, default latency values, and vendor-setting decoder macros.

## Important APIs/data structures
The file declares `__rtsx_pci_write_phy_register()`, `__rtsx_pci_read_phy_register()`, all supported chip `*_init_params()` functions, `rtsx_gops_pm_reset()`, `rtsx_set_ltr_latency()`, `rtsx_set_l1off_sub()`, OCP helper functions, and OOBS polling helpers. It also defines `map_sd_drive()` and `set_pull_ctrl_tables()`.

Macro APIs decode common vendor settings for MMC support, RTD3, ASPM, SD30 drive strength, card drive strength, reverse socket, card-detect reverse, and write-protect reverse.

## Control flow
The header has no direct runtime flow. In practice, `rtsx_pcr.c` uses the initializer prototypes for PCI PID dispatch, and variant files use the helper declarations and defaults to populate `struct rtsx_pcr`. The macros control initialization branches that decide capabilities, socket polarity, ASPM policy, and drive strength.

## Dependencies
It includes `linux/rtsx_pci.h`, which supplies core Realtek types, register constants, and helper macros. It is consumed by the generic PCI controller and multiple variant implementation files.

## Integration points
This is the local contract between `rtsx_pcr.c` and chip-specific files such as RTS5261 and RTS5264. It lets variants call generic helpers, and lets the generic core call variant initializers without needing variant-internal details.

## Risks
Incorrect default latency values or vendor-setting decoder macros affect every variant that uses them. The declarations must match the actual exported functions; mismatches would break build or, if hidden by stale prototypes, cause subtle callback misuse. The `set_pull_ctrl_tables()` macro assumes exact naming conventions for per-device pull tables.

## Test/build signals
Successful compilation of the Realtek PCIe card-reader core and variants is the primary build signal. Runtime validation is indirect through correct PID dispatch, capability detection, ASPM/LTR programming, and OCP helper behavior.
