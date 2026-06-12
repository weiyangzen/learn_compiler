# Research: sources/linux/drivers/pci/pcie/aspm.c

## Purpose

`aspm.c` implements PCIe Active State Power Management and related Latency Tolerance Reporting/L1 Substate save-restore support. The top-level LTR/L1SS helpers are built even without full ASPM policy control, while the `CONFIG_PCIEASPM` section manages link-state objects, policy, sysfs controls, latency validation, Clock PM, and hardware programming.

## Important APIs/Data Structures

Public PCI core hooks include `pci_save_ltr_state()`, `pci_restore_ltr_state()`, `pci_configure_aspm_l1ss()`, `pci_save_aspm_l1ss_state()`, `pci_restore_aspm_l1ss_state()`, `pcie_aspm_init_link_state()`, `pcie_aspm_exit_link_state()`, `pcie_aspm_pm_state_change()`, `pcie_aspm_powersave_config_link()`, `pci_disable_link_state()`, `pci_enable_link_state()`, locked variants, `pcie_aspm_remove_cap()`, `pci_configure_ltr()`, and `pci_bridge_reconfigure_ltr()`.

The central structure is `struct pcie_link_state`, representing one PCIe link from an upstream component to a downstream function 0. It tracks parent/root links, supported/default/capable/enabled/disabled ASPM states, and Clock PM capability/default/enabled/disabled state. Global state includes `aspm_lock`, `link_list`, `aspm_policy`, `aspm_disabled`, `aspm_force`, and `aspm_support_enabled`.

## Control Flow

Enumeration calls configure/save helpers for LTR and L1SS state. `pcie_aspm_init_link_state()` validates the downstream slot, allocates a link state for downstream ports, initializes ASPM capability, initializes Clock PM capability, applies an initial conservative policy, and updates sysfs visibility.

Capability initialization configures common clock when possible, temporarily disables L0s/L1 while reading and programming L1 substates, derives support from both link partners, records firmware defaults, and checks endpoint acceptable latencies along the path. L1.2 timing is computed from both ports and encoded into L1SS registers with the required disable/program/enable ordering.

Policy changes and driver/sysfs enable/disable requests recalculate desired states, mask out disabled or latency-disallowed states, program L1SS before L1, then program parent and child Link Control registers in spec-defined order. PM state changes re-run latency checks and reconfigure affected paths.

## Dependencies

The file depends on PCIe capability accessors, bus/device lists protected by `pci_bus_sem`, saved capability buffers, device tree detection, module parameters, sysfs attribute groups, and PCI power state fields. It also depends on host bridge `native_ltr` ownership for enabling LTR.

## Integration Points

`pci.h` declares the hooks used by enumeration, PM, and drivers. Sysfs exposes per-link controls under a `link` attribute group. Driver-facing APIs let device drivers opt out of or request link states. The global module parameter `pcie_aspm.policy` and boot parameter `pcie_aspm=` control default behavior.

## Risks

ASPM is timing-sensitive. Incorrect L1SS programming order can violate PCIe requirements. Enabling ASPM on pre-1.1 or broken devices can cause hangs, which is why sanity checks, blacklist behavior, `pcie_aspm=force`, and driver opt-out exist. Latency calculations are conservative but rely on advertised values. Lock ordering around `pci_bus_sem` and `aspm_lock` is also important.

## Test/Build Signals

Build signals include `CONFIG_PCIEASPM` enabled and disabled, plus policy choice variants. Runtime signals include `/sys/module/pcie_aspm/parameters/policy`, per-device `link/*` attributes, logs for disabled or forced ASPM, stable suspend/resume LTR/L1SS restoration, successful hotplug link-state cleanup, and no regressions in devices using `pci_disable_link_state()` or `pci_enable_link_state()`.
