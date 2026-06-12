# Research: sources/linux/drivers/bcma/driver_pci.c

## Purpose
This file implements BCMA PCIe core support when the PCIe core is acting as a client endpoint rather than a host bridge. It provides indirect register access helpers, SERDES/MDIO workarounds, SPROM-access preparation, and a few runtime power-management adjustments used by the broader BCMA bus layer.

## Important APIs/Data Structures
- `u32 bcma_pcie_read(struct bcma_drv_pci *pc, u32 address)`: indirect PCIe register read through `BCMA_CORE_PCI_PCIEIND_ADDR/DATA`.
- `bcma_pcie_mdio_read`, `bcma_pcie_mdio_write`, `bcma_pcie_mdio_writeread`: SERDES MDIO transactions used for PHY/PLL workarounds.
- `void bcma_core_pci_early_init(struct bcma_drv_pci *pc)`: one-time pre-SPROM setup, including hostmode detection and SPROM core-index fixup.
- `void bcma_core_pci_init(struct bcma_drv_pci *pc)`: main init entry; dispatches to hostmode or clientmode setup.
- `void bcma_core_pci_power_save(struct bcma_bus *bus, bool up)`: revision-specific MDIO sequences for low-power states on PCI-hosted devices.
- `void bcma_core_pci_up/down(struct bcma_drv_pci *pc)`: runtime ASPM/L1 timer adjustments.
- Core state lives in `struct bcma_drv_pci`, especially `core`, `hostmode`, `early_setup_done`, and `setup_done`.

## Control Flow
- Early users call `bcma_core_pci_early_init()` before SPROM access. It short-circuits if already done, detects whether the core is in host mode, and otherwise patches the SPROM PCI-core index field via `bcma_core_pci_fixcfg()`.
- Full initialization goes through `bcma_core_pci_init()`. It reuses early init, then dispatches either to `bcma_core_pci_hostmode_init()` from `driver_pci_host.c` or the local `bcma_core_pci_clientmode_init()`.
- Clientmode initialization is small but hardware-specific: `bcma_pcicore_serdes_workaround()` programs RX polarity and PLL bits via MDIO, then `bcma_core_pci_config_fixup()` sets the SPROM bit that allows L2/L3-ready exit without PERST.
- Runtime resume/suspend-like transitions use `bcma_core_pci_power_save()` and `bcma_core_pci_up/down()` to reprogram MDIO and L1 timeout behavior for specific PCIe core revisions.

## Dependencies
- Private BCMA register helpers and type definitions from `bcma_private.h` and `<linux/bcma/bcma.h>`.
- Hostmode detection and setup from `driver_pci_host.c`.
- PCIe register/MDIO register definitions from BCMA core headers.
- Delay primitives `udelay`, `usleep_range` for hardware polling.

## Integration Points
- `main.c` calls `bcma_core_pci_early_init()` during bus registration before SPROM loading, then `bcma_core_pci_init()` during normal core initialization.
- `host_pci.c` runtime helpers call `bcma_core_pci_up()` and `bcma_core_pci_down()` for PCI-hosted BCMA buses.
- `bcma_core_pci_power_save()` is exported for other BCMA/board code that wants PCIe power-state tuning.

## Risks
- MDIO polling loops rely on revision-specific timing and magic values; unsupported revisions may fail silently rather than hard-failing.
- `bcma_core_pci_power_save()` only handles selected revision windows, so behavior is intentionally uneven across hardware families.
- The file assumes hostmode and clientmode require different init paths; misdetecting host mode would skip endpoint fixups or run host-only code.

## Test/Build Signals
- Built as part of the BCMA subsystem rather than as a standalone module.
- Exported symbols `bcma_core_pci_power_save` indicate external runtime use.
- Success is largely inferred from later stages: SPROM becomes readable, PCIe endpoint traffic works, and resume/runtime power transitions no longer hang on affected revisions.
