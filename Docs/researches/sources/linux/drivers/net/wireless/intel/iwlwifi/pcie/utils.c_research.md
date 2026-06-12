# Research: sources/linux/drivers/net/wireless/intel/iwlwifi/pcie/utils.c

## Purpose
This file provides PCIe diagnostic dumping for iwlwifi transport failures. `iwl_trans_pcie_dump_regs()` captures PCI configuration space, selected memory-mapped device registers, AER capability data, parent port configuration, and root-port AER state once per driver lifetime.

## Important APIs/data structures
The only exported function in this file is `iwl_trans_pcie_dump_regs(struct iwl_trans *trans, struct pci_dev *pdev)`. It uses fixed dump sizes for device PCI config, device MMIO, parent PCI config, and PCIe AER structures. It allocates a temporary atomic buffer, builds a per-device `print_hex_dump()` prefix, and uses `pcie_dbg_dumped_once` to suppress repeated dumps.

## Control flow
On first invocation, the function allocates a buffer large enough for all dump variants plus a textual prefix. It logs an error banner, reads the Wi-Fi device PCI config space, dumps device MMIO through `iwl_read32()`, optionally dumps the device AER extended capability, then walks to the parent bridge and root port to dump their config/AER state. Any PCI config read failure emits the partial dump and reports the failed offset before cleanup.

## Dependencies
The file depends on Linux PCI helpers (`pci_read_config_dword()`, `pci_find_ext_capability()`, `pcie_find_root_port()`), kernel hex dumping, GFP atomic allocation, iwlwifi logging (`IWL_ERR()`), and register reads through `iwl-io.h`.

## Integration points
This diagnostic helper is called from PCIe transport error paths when a transaction fails or the bus appears unhealthy. It complements iwlwifi reset/NMI handling by preserving bus-visible state before later recovery changes the device.

## Risks
The function intentionally runs in failure contexts and uses `GFP_ATOMIC`, so allocation may fail and skip diagnostics. The static one-shot guard can hide later failures from a different device in the same module lifetime. Dump-size constants must stay within PCI config/MMIO limits and the AER register loop bounds must match Linux PCI definitions.

## Test/build signals
Build signals are PCIe iwlwifi compilation with `pcie/utils.h`. Runtime signals are the one-time "iwlwifi transaction failed, dumping registers" log and hex dumps. Error-path testing should confirm partial dumps appear if config reads fail and that repeated calls do not flood logs.
