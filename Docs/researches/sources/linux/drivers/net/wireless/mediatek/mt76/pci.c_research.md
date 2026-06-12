# Research: sources/linux/drivers/net/wireless/mediatek/mt76/pci.c

## Purpose
This file provides small PCIe ASPM helpers used by mt76 PCI drivers to detect and disable link power-saving states that may be unsafe for some devices.

## Important APIs/Data Structures
It exports `mt76_pci_disable_aspm(struct pci_dev *pdev)` and `mt76_pci_aspm_supported(struct pci_dev *pdev)`. Both read `PCI_EXP_LNKCTL` from the endpoint and, when present, the upstream bridge through `pdev->bus->self`.

## Control Flow
`mt76_pci_aspm_supported` reads endpoint and parent ASPM fields and returns false if both are already disabled. `mt76_pci_disable_aspm` reads the same fields, logs enabled L0s/L1 states, first tries `pci_disable_link_state` when PCIEASPM is enabled, and falls back to clearing the endpoint and parent link-control bits.

## Dependencies
The file depends on Linux PCIe capability helpers and mt76 export conventions. It has no direct dependency on mt76 device state beyond inclusion of `mt76.h`.

## Integration Points
PCIe chip drivers can call these helpers during probe or resume before MMIO/DMA setup, reducing link-state-related bus hangs.

## Risks
Fallback writes assume the endpoint and parent should have matching ASPM settings. Incorrect use on platforms that rely on ASPM can affect power consumption, while failing to disable ASPM can leave timing-sensitive devices unstable.

## Test/Build Signals
Build signal is compilation with `CONFIG_PCI`. Runtime signals are the informational "disabling ASPM" log and stable PCIe register/DMA access after probe.
