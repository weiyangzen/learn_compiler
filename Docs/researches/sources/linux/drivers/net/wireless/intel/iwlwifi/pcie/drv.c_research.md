# Research: sources/linux/drivers/net/wireless/intel/iwlwifi/pcie/drv.c

## Purpose
This file is the PCI bus driver entry point for iwlwifi PCIe devices. It declares supported PCI IDs, maps them to MAC configurations, provides a secondary device-info matching table for CNV/RF/subdevice variants, implements probe/remove and suspend/resume glue, and registers/unregisters the Linux `pci_driver`.

## Important APIs/data structures
- `iwl_hw_card_ids[]` is the `struct pci_device_id` table exported through `MODULE_DEVICE_TABLE`.
- `iwl_dev_info_table[]` maps device/subdevice/RF attributes to `struct iwl_mac_cfg` entries and optional human-readable names.
- `iwl_pci_find_dev_info()` searches the device-info table from newest to oldest while applying optional matches for device, masked subdevice, RF type, CDB, RF ID, bandwidth limit, and discrete/integrated status.
- `iwl_pci_probe()` enables the PCI device, maps BAR0, reads `CSR_HW_REV`, and delegates transport allocation to `iwl_pci_gen1_2_probe()`.
- `iwl_pci_remove()` delegates teardown to `iwl_pcie_gen1_2_remove()`.
- Power-management hooks `iwl_pci_suspend()`, `_iwl_pci_resume()`, `iwl_pci_resume()`, and `iwl_pci_restore()` handle retry-timeout setup, power-off detection, NIC reactivation, rfkill interrupt setup, and WoWLAN-sensitive resume behavior.
- `iwl_pci_register_driver()` and `iwl_pci_unregister_driver()` wrap `pci_register_driver()` and `pci_unregister_driver()`.

## Control flow
At module registration, the kernel matches devices against `iwl_hw_card_ids[]`; each table entry stores a checked pointer to a `struct iwl_mac_cfg`. Probe repairs an invalid BAR0 state if needed, enables the PCI function with managed APIs, sets bus mastering, requests BAR regions, maps BAR0, validates that `CSR_HW_REV` is readable, and then hands the hardware base and revision to the gen1/2 PCIe transport probe.

Device-info lookup is separate from PCI ID matching and is used for newer families whose exact configuration depends on CNV/RF attributes. It walks the table backward so later, more-specific entries win. Masked subdevice matching is validated by compile-time macros that require contiguous masks.

Suspend is intentionally empty because WoWLAN may leave the NIC alive. Resume disables PCI retry timeout, checks whether the device lost power using scratch register bits on newer devices or NIC access on older devices, optionally re-prepares and activates hardware and notifies op mode power-off, then either leaves WoWLAN resume to D3 code or reconfigures MSI-X/rfkill interrupt tracking for a stopped device.

## Dependencies
This file depends on Linux PCI and PM frameworks, ACPI-adjacent firmware config headers, iwlwifi MAC configuration symbols, CSR register definitions, gen1/2 PCIe transport internals, and optional build configs `CONFIG_IWLDVM`, `CONFIG_IWLMVM`, `CONFIG_IWLMLD`, and `CONFIG_IWLWIFI_KUNIT_TESTS`. Many table rows are conditionally compiled according to enabled op modes.

## Integration points
The file is the bridge between kernel PCI discovery and the iwlwifi transport/op-mode stack. `iwl_pci_probe()` creates the transport through `iwl_pci_gen1_2_probe()`, while remove tears it down. Resume interacts with transport state, op-mode callbacks, NIC activation, MSI-X configuration, rfkill status tracking, and WoWLAN/D3 resume paths. KUnit can inspect exported card IDs and device-info table size when enabled.

## Risks
The static tables are large and order-sensitive; later `iwl_dev_info_table` entries override earlier generic matches. Mis-specified masks, RF attributes, or config pointers can bind hardware to the wrong firmware/configuration. Resume logic must not reset a live WoWLAN device, but must recover devices that lost power; scratch interpretation and NIC-access probing are therefore high-risk. Probe reads CSR before transport allocation, so BAR mapping and hardware-revision validation failures must return cleanly without transport cleanup.

## Test/build signals
Build signals include compilation under each op-mode combination and KUnit visibility of table exports when configured. Runtime signals include successful PCI binding, non-`0xffffffff` hardware revision reads, correct selected MAC configuration, clean remove, resume without disrupting WoWLAN, rfkill interrupt delivery after resume, and no probe failure on systems with BAR0 runtime-PM races. Table tests should cover masked subdevice matching, newest-entry precedence, RF/CDB/bandwidth/discrete filters, and absent-match fallback.
