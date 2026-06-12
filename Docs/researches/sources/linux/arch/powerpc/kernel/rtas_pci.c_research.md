# Research: sources/linux/arch/powerpc/kernel/rtas_pci.c

## Purpose
This file supplies PCI configuration-space accessors backed by RTAS services, plus host-bridge setup glue for RTAS-managed PowerPC platforms.

## Important APIs/Data Structures
- `rtas_pci_dn_read_config()` and `rtas_pci_dn_write_config()`: low-level config-space helpers that operate on `struct pci_dn`.
- `rtas_pci_ops`: `struct pci_ops` implementation installed on RTAS host bridges.
- `init_pci_config_tokens()`: resolves firmware tokens for generic and IBM-specific PCI config access.
- `get_phb_buid()` and `rtas_setup_phb()`: host-bridge metadata setup helpers.

## Control Flow
- Each read/write first validates the `pci_dn`, config offset, and optional extended config support. If EEH has blocked config access, the operation fails early.
- The access path computes the RTAS config address, optionally includes the PHB BUID, and chooses either generic or IBM-specific RTAS tokens.
- `rtas_pci_read_config()` also checks for the all-ones EEH error pattern and maps that to `PCIBIOS_DEVICE_NOT_FOUND` when EEH reports failure.
- `rtas_setup_phb()` applies the historical Python bridge workaround, reads `bus-range`, installs `rtas_pci_ops`, and records the PHB BUID.

## Dependencies
- PCI core structures, Open Firmware address/property helpers, and EEH support.
- `rtas_call()` and token lookup from `rtas.c`.
- MMIO accessors for the Python bridge workaround.

## Integration Points
- Platform PCI host-bridge initialization calls `rtas_setup_phb()` to install this file's `pci_ops`.
- Other PowerPC PCI code can call `rtas_pci_dn_read_config()` or `rtas_pci_dn_write_config()` directly when it already has a `pci_dn`.

## Risks
- Config-space support above 256 bytes depends on DT-provided `pci_ext_config_space`; a bad `pci_dn` description changes access behavior.
- The Python workaround writes bridge registers directly and is specific to a legacy hardware model.
- Error handling mixes RTAS errors, EEH state, and `PCIBIOS_*` return conventions.

## Test/Build Signals
- The read/write paths compile different checks under `CONFIG_EEH`.
- `init_pci_config_tokens()` must run before RTAS-backed PCI access is usable.
- No standalone tests are present; probe-time PHB setup and runtime config reads are the practical validation path.
