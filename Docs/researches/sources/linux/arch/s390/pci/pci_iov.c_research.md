# Research: sources/linux/arch/s390/pci/pci_iov.c

## Purpose
Implements the s390-specific SR-IOV glue needed to map VF resources and link discovered virtual
functions back to their parent physical functions.

## Important APIs/Data Structures
Important elements are the synthetic resource parent `iov_res`, resource helper
`zpci_iov_map_resources()`, unlink helper `zpci_iov_remove_virtfn()`, PF search helper
`zpci_iov_find_parent_pf()`, and VF setup routine `zpci_iov_setup_virtfn()`.

## Control Flow
Control flow starts by marking SR-IOV BAR resources as children of a shared memory parent so generic
resource handling can reason about them. When a VF is discovered, the code looks for a PF on the
same `zpci_bus`, derives the expected VF `devfn` from the PF’s SR-IOV layout, and if it matches,
creates the sysfs PF/VF link and stores the backpointer in `virtfn->physfn`.

## Dependencies
Depends on generic PCI SR-IOV helpers such as `pci_iov_sysfs_link()`, `pci_iov_remove_virtfn()`, and
`pci_iov_virtfn_devfn()`, as well as zPCI bus topology information. The implementation is compiled
only when `CONFIG_PCI_IOV` is enabled.

## Integration Points
Integration happens at PCI device add/remove time through hooks in the bus-management code. Without
this layer, discovered zPCI VFs would remain visible as plain devices but would not be wired into
Linux’s PF/VF relationships or SR-IOV sysfs model.

## Risks
The main risks are incorrect VF matching when requester IDs or SR-IOV stride assumptions are wrong,
and link cleanup races during VF removal. Another risk is that isolated VFs intentionally do not
find a PF, which is correct but easy to misinterpret during debugging.

## Test/Build Signals
Build signals are the direct use of SR-IOV core APIs and the public helpers consumed from
`pcibios_bus_add_device()` and device removal paths. There are no standalone tests in this file.
