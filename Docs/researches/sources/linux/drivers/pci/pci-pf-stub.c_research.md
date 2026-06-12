# Research: sources/linux/drivers/pci/pci-pf-stub.c

## Purpose

This file implements a minimal PCI driver that binds to whitelisted SR-IOV Physical Functions needing no real PF driver but needing simple SR-IOV configuration support.

## Important APIs/Data Structures

- `pci_pf_stub_whitelist` lists PF device IDs the driver may bind to.
- `pci_pf_stub_probe()` logs that the device was claimed and otherwise performs no setup.
- `pf_stub_driver` registers the PCI driver and uses `pci_sriov_configure_simple` for `.sriov_configure`.
- `module_pci_driver()` wires module init and exit.

## Control Flow

The PCI core matches only devices in the whitelist. Probe logs a claim message and returns success. SR-IOV sysfs configuration requests are handled by the generic simple SR-IOV helper.

## Dependencies

The file depends on PCI driver core, PCI vendor/device ID definitions, module infrastructure, and generic SR-IOV configuration support.

## Integration Points

It integrates with the PCI bus driver model as a normal `struct pci_driver`. It gives selected PFs a bound driver so VF enablement can be managed even when no functional PF driver is otherwise needed.

## Risks

The whitelist is the safety boundary. Adding devices that require hardware initialization, reset handling, or runtime PM would be unsafe because this driver intentionally does none of that. It should not bind broadly.

## Test/Build Signals

- Build signal: module builds and exports a PCI device table.
- Probe signal: whitelisted PFs log "claimed by pci-pf-stub".
- SR-IOV signal: `sriov_numvfs` operations use `pci_sriov_configure_simple`.
