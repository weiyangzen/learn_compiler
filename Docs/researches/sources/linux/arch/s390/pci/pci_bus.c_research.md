# Research: sources/linux/arch/s390/pci/pci_bus.c

## Purpose
Manages s390 zPCI bus objects, assigns PCI functions to synthetic root buses, and bridges zPCI
discovery into the generic PCI core.

## Important APIs/Data Structures
Key state lives in the global `zbus_list`, `zbus_list_lock`, and `zpci_nb_devices`. The main objects
are `struct zpci_bus` and `struct zpci_dev`, with helpers such as `zpci_bus_prepare_device()`,
`zpci_bus_device_register()`, `zpci_bus_scan_bus()`, `zpci_bus_scan_device()`, and
`pcibios_bus_add_device()`.

## Control Flow
Registration starts by picking topology from `tid` or `pchid`, reusing or allocating a `zpci_bus`,
then creating a root bus and MSI parent domain on first use. Device addition sets `devfn`, inserts
the function into the bus slot table, initializes the hotplug slot, and later scanning enables the
function, installs BAR resources, and hands the device to PCI core discovery.

## Dependencies
Depends on PCI core bus creation and scan helpers, DMA direct mapping, IRQ-domain support,
`pci_bus.h`, and `pci_iov.h`. It also relies on zPCI-specific helpers such as
`zpci_enable_device()`, `zpci_setup_bus_resources()`, `zpci_init_slot()`, and domain allocation
routines.

## Integration Points
This file is the main lifecycle hinge between platform CLP-discovered functions and generic Linux
PCI enumeration. It also wires SR-IOV VF setup into `pcibios_bus_add_device()` and ensures DMA
ranges are published before drivers probe.

## Risks
The main risks are refcount and list lifetime bugs around `kref_put_mutex()`, incorrect
multifunction `devfn` derivation from Requester IDs, and mismatched resource publication if
enable/setup partially succeeds. Isolated VF handling is another subtle case because the code
intentionally creates a private bus/domain even when a matching topology already exists.

## Test/Build Signals
Build signals are the exported entry points used by the rest of the zPCI stack and the architecture
hook `pcibios_bus_add_device()`. There are no self-tests in the file; practical validation comes
from successful bus creation, scan/remove cycles, DMA range setup, and VF/PF linking during boot or
hotplug.
