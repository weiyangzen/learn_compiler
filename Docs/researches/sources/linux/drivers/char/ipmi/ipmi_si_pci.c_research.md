# Research: sources/linux/drivers/char/ipmi/ipmi_si_pci.c

## Purpose
Discovers IPMI system interfaces exposed on PCI, classifies them as SMIC/KCS/BT, selects port-I/O or MMIO setup, and hands the result to the shared SI layer.

## Important APIs/data structures
- `ipmi_pci_probe()`: main PCI bind path; determines interface type from `pdev->class`, enables the device, chooses `ipmi_si_port_setup()` or `ipmi_si_mem_setup()`, derives IRQ data, and calls `ipmi_si_add_smi()`.
- `ipmi_pci_probe_regspacing()`: KCS-only heuristic that writes an invalid command and probes for 1/4/16-byte register spacing.
- `ipmi_pci_blacklist[]`: excludes known non-IPMI devices misclassified by PCI class.
- Module parameter `trypci`: gates driver registration.

## Control flow
- Init registers the PCI driver only if `si_trypci` is true.
- Probe rejects blacklisted devices, maps interface type from PCI class, then enables the device and selects I/O space handling from BAR0 flags.
- For KCS, it temporarily sets up I/O repeatedly to auto-detect spacing before final registration.
- Remove/shutdown unwind through `ipmi_si_remove_by_dev()` and `pci_unregister_driver()`.

## Dependencies
- PCI core APIs, resource flags, and `pcim_enable_device()`.
- Shared SI core helpers, especially `ipmi_si_add_smi()`, `ipmi_std_irq_setup()`, and the transport descriptors in `ipmi_si.h`.

## Integration points
- Bridges PCI enumeration into the common SI state-machine stack.
- Reuses the lower-level port/MMIO backends instead of touching registers directly.

## Risks
- The regspacing probe performs live writes to the interface; bad hardware behavior here would affect discovery.
- Device-type detection trusts PCI class codes except for a small blacklist.
- IRQ setup is opportunistic; zero IRQ falls back to polled behavior.

## Test/build signals
- Build signal is the PCI ID table and `module_param_named(trypci, ...)`.
- Runtime signals include probe logs showing BAR, regsize, spacing, IRQ, plus errors on enable/setup failures.
