# Research: sources/linux/drivers/net/ethernet/oki-semi/Kconfig

## Purpose
This Kconfig file declares the top-level OKI Semiconductor Ethernet vendor menu. It gates OKI-specific Ethernet driver options behind `NET_VENDOR_OKI` and includes the PCH Gigabit Ethernet submenu.

## Important APIs/Data Structures
The key symbol is `NET_VENDOR_OKI`, a boolean defaulting to `y` and depending on `PCI`. When enabled, the file sources `drivers/net/ethernet/oki-semi/pch_gbe/Kconfig`, which defines the actual buildable driver symbol.

## Control Flow
Kconfig evaluation first presents the vendor grouping if PCI is available. If `NET_VENDOR_OKI` is selected, the nested `pch_gbe` Kconfig file is parsed and its driver options become visible. If the vendor symbol is disabled, OKI-specific driver questions are skipped without directly changing compiled objects by itself.

## Dependencies
The file depends only on the kernel Kconfig system and the global `PCI` symbol. Its nested dependency chain is delegated to `pch_gbe/Kconfig`.

## Integration Points
The file is integrated from the broader Ethernet vendor Kconfig hierarchy. Its `source` directive links the vendor menu to the PCH GbE driver configuration, and the matching Makefile uses the nested driver symbol to descend into `pch_gbe/`.

## Risks
The vendor symbol is a menu gate, not a driver object selector. Misinterpreting it as sufficient to build hardware support would miss the need for `PCH_GBE`. Because it depends on `PCI`, compile-test or architecture scenarios without PCI cannot expose the nested driver.

## Test/Build Signals
Configuration tests should verify that `NET_VENDOR_OKI=n` hides `PCH_GBE`, while `NET_VENDOR_OKI=y` with suitable architecture/PTP dependencies exposes it. Build output should only enter `drivers/net/ethernet/oki-semi/pch_gbe/` when `CONFIG_PCH_GBE` is enabled.
