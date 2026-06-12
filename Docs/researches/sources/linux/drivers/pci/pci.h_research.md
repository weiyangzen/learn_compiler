# Research: sources/linux/drivers/pci/pci.h

## Purpose

`pci.h` is the private PCI core header used by PCI and PCIe implementation files. It centralizes internal constants, state structures, inline helpers, configuration-space access macros, and cross-file prototypes that are not part of the public PCI driver API. For this work item, it is the contract surface that ties PCIe port services, AER, DPC, ASPM, PTM, PME, reset, power management, resources, and bus walking together.

## Important APIs/Data Structures

Important constants include PCIe link timing values such as `PCIE_LINK_RETRAIN_TIMEOUT_MS`, reset and PERST timing values, TLP format/type encodings, PCIe message routing and code values, and `PCI_EXP_AER_FLAGS`, the Device Control bits used to enable AER reporting. `PCI_FIND_NEXT_CAP` and `PCI_FIND_NEXT_EXT_CAP` are macro implementations for standard and extended capability list traversal with TTL bounds to avoid infinite loops.

The header defines `struct pci_cap_saved_data` and `struct pci_cap_saved_state` for saved capability state, `struct pci_sriov` for SR-IOV PF/VF state, `struct aer_err_info` for AER processing, `struct rcec_ea` for cached RCEC endpoint association, `struct pci_dev_reset_methods`, `struct pci_reset_fn_method`, and `struct pci_eq_presets`.

Key inline helpers include PCI resource classification and reverse lookup, bridge/downstream-port tests, power-manageability tests, PCIe speed conversions, link-speed cache update, PCI error-state transitions, and per-device private flag manipulation.

## Control Flow

As a header, it does not own runtime control flow, but it shapes many flows through declarations and inline helpers. Capability search macros walk config-space linked lists by repeatedly reading capability headers and stopping on invalid positions, zero headers, matching IDs, or TTL exhaustion. Error-state helpers use atomic exchange/compare-exchange to constrain transitions between normal, frozen, and permanent-failure I/O states. Link-speed update helpers translate Link Status fields into cached bus speed and FLIT mode, then emit trace events.

## Dependencies

The header depends on public kernel PCI types from `<linux/pci.h>`, alignment and bitfield helpers, trace events, resource structures, ACPI/OF configuration conditionals, and numerous `CONFIG_*` feature gates. Many declarations are compiled into stubs when their feature is disabled, which lets callers avoid scattering preprocessor guards.

## Integration Points

The listed PCIe files consume this header for AER status clearing and recovery declarations, DPC declarations, ASPM/LTR hooks, PTM hooks, link retraining, link status updates, power-management helpers, and PCIe port service interactions. It also exposes attribute groups such as `aer_stats_attr_group`, `aer_attr_group`, and `aspm_ctrl_attr_group` to device/sysfs setup code.

## Risks

Because this header defines private cross-subsystem contracts, changes have wide blast radius. Risks include capability traversal bugs causing missed or looping capability discovery, stale saved-state layouts mismatching save/restore users, incorrect stubs hiding feature-disabled behavior changes, and lock/context mistakes around helpers such as `pci_dev_set_io_state()` and `__pcie_update_link_speed()`.

## Test/Build Signals

Build coverage depends heavily on configuration matrices: `CONFIG_PCIEAER`, `CONFIG_PCIE_DPC`, `CONFIG_PCIEPORTBUS`, `CONFIG_PCIEASPM`, `CONFIG_PCIE_PTM`, `CONFIG_PCI_IOV`, `CONFIG_ACPI`, `CONFIG_OF`, and others. Useful runtime signals are AER sysfs group creation, ASPM link sysfs visibility, DPC state save/restore, PTM enable/disable, PCIe link speed trace events, and successful compilation of both enabled and stubbed feature configurations.
