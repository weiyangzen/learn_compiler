# Research: sources/linux/drivers/net/wireless/ath/ath12k/pci.h

## Purpose

This header defines the ath12k PCI transport types, register constants, MSI layout structures, family-driver registration contract, and public PCI helper APIs consumed by MHI, QMI, CE, and core code.

## Important APIs/Data Structures

- `struct ath12k_pci` is the transport-private state embedded after `ath12k_base`; it stores the PCI device, MHI controller, MSI configuration, MHI state bits, BAR window state, IRQ flags, QMI instance, DMA mask, device-family ops, register bases, and ASPM state.
- `struct ath12k_msi_user` and `struct ath12k_msi_config` describe MSI vector allocation by user name.
- `struct ath12k_pci_ops` provides optional wake/release hooks around MMIO access.
- `struct ath12k_pci_device_family_ops` and `struct ath12k_pci_driver` let chipset-family modules supply probe and arch init/deinit logic.
- Public helpers expose MSI assignment/address lookup, CE MSI index lookup, service-to-pipe mapping, MMIO read/write, CE/ext IRQ control, HIF suspend/resume/start/stop, power up/down, and PCI family driver registration.

## Control Flow

The inline `ath12k_pci_priv()` retrieves transport state from `ab->drv_priv`. Family modules register with `ath12k_pci_register_driver()`, after which the shared PCI driver uses the family ID table to call family callbacks. Runtime code uses the helpers declared here through the HIF op table or directly from MHI/QMI setup.

## Dependencies

- Linux MHI and PCI headers.
- ath12k core definitions from `core.h`.
- Hardware register addresses and masks in this header are used by `pci.c` and `mhi.c` for reset, windowing, QRTR instance programming, and PCIe link handling.

## Integration Points

- MHI uses `struct ath12k_pci`, MSI assignment, and register read/write helpers.
- QMI setup uses CE/service mapping and QMI instance fields.
- Core/HIF code uses start/stop/power/IRQ helpers through `ath12k_hif_ops`.
- Chip-specific PCI modules register themselves with the family driver interface rather than duplicating common PCI transport code.

## Risks

- `struct ath12k_pci` fields are shared across power, IRQ, MHI, and MMIO paths; changes require auditing concurrency and lifetime.
- Register constants are device-family-sensitive. New hardware may need different `reg_base` data or additional abstraction.
- MSI user names are string-matched, so configuration and callers must agree exactly on names such as `"MHI"`, `"CE"`, and `"DP"`.
- `ath12k_pci_priv()` assumes the core allocation size and `drv_priv` layout are correct.

## Test/Build Signals

- Build signal: family-specific PCI modules can include this header, register drivers, and call exported helpers.
- Runtime signal: a registered family probes successfully, obtains MSI assignments, maps services to CE pipes, and transitions through HIF power/start/stop paths.
