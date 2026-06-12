# Research: sources/linux/drivers/net/ethernet/amd/xgbe/xgbe-pci.c

## Purpose
This file is the PCI bus binding for XGBE v2/v3 devices. It enables PCI devices, maps BARs, discovers XPCS indirect-window parameters, reads MAC/port property registers, configures DMA and interrupt resources, selects version data, registers the common netdev, and implements PCI suspend/resume.

## Important APIs and Data Structures
- `xgbe_config_multi_msi()` and `xgbe_config_irqs()` allocate MSI/MSI-X or fallback single INTx/MSI vectors and populate `pdata` IRQ fields.
- `xgbe_pci_probe()` is the main PCI probe path.
- `xgbe_pci_suspend()` and `xgbe_pci_resume()` manage device power, IRQ quiescing, PCI state, and PHY low-power mode.
- `xgbe_v2a`, `xgbe_v2b`, and `xgbe_v3` are `struct xgbe_version_data` instances selected by PCI IDs.
- `xgbe_pci_table[]` binds AMD device IDs `0x1458`, `0x1459`, and `0x1641`.

## Control Flow
Probe allocates common private data, stores PCI and version data, enables the PCI device, maps memory BARs, assigns XGMAC/XPCS/I2C/property register pointers, determines XPCS indirect addressing registers from root complex/device family, reads XPCS window parameters either through SMN for v3 or MMIO for v2, enables interrupts in hardware, validates the MAC address, sets clock/coherency defaults, reads port property registers, derives queue/channel/FIFO limits, calls `xgbe_set_counts()`, configures IRQ vectors, then calls `xgbe_config_netdev()`.

Remove calls common netdev deconfiguration, frees IRQ vectors, disables device interrupts, and frees private data. Suspend powers down a running netdev, disables and synchronizes IRQs, sets PCS low-power mode, disables PCI bus mastering, saves state, disables the device, and enters D3hot. Resume reverses PCI state, reenables interrupts, clears low-power mode, powers up the netdev, and schedules restart work.

## Dependencies
The file depends on Linux PCI APIs, XGBE SMN helper functions, XGBE register definitions, version data flags, and common XGBE allocation/configuration functions. It also depends on AMD root/device IDs to choose XPCS indirect window definitions and workaround flags.

## Integration Points
- Registered by `xgbe_pci_init()` from `xgbe-main.c` module initialization.
- Feeds bus-specific resources into `xgbe-main.c`, `xgbe-mdio.c`, `xgbe-i2c.c`, and PHY v2 via `pdata`.
- Uses `xgbe-smn.h` for v3 XPCS access setup when `XGBE_XPCS_ACCESS_V3` is selected.
- IRQ allocation choices affect main, ECC, I2C, AN, and per-channel DMA interrupt routing throughout the driver.

## Risks
The probe path mutates shared `xgbe_version_data` workaround fields based on detected root device; because these structures are static, that can affect all devices using the same version data instance. XPCS window setup is hardware-family specific and any wrong register selection breaks PCS access. Single-IRQ fallback changes ISR execution context and channel count limits. Suspend must synchronize all possible IRQ sources before disabling device state, or handlers can touch invalid registers.

## Test and Build Signals
Build signals include PCI PM macro availability and SMN helper declarations. Runtime signals include successful probe for each PCI ID, valid MAC address extraction, correct queue and FIFO sizing from property registers, MSI-X and single-IRQ fallback behavior, XPCS access on v2 and v3 devices, suspend/resume with link restart, and clean remove/unload.
