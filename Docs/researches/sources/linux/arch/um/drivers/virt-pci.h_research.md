# Research: sources/linux/arch/um/drivers/virt-pci.h

## Purpose
- Declares the abstract UML PCI device model and the callback table used by synthetic PCI functions to implement config and BAR operations.

## Important APIs/Data Structures
- Key types include declared structs `um_pci_device`, `um_pci_ops`.
- Primary callable surface includes `long`, `um_pci_device_register`, `um_pci_device_unregister`, `um_pci_platform_device_register`.

## Control Flow
- This header has no standalone runtime path; consumers either expand its macros/inlines at compile time or link against the extern declarations it advertises.
- Preprocessor inclusion of `linux/pci.h` shapes the active definitions before any caller compiles.

## Dependencies
- It directly includes `linux/pci.h`, which indicates whether it depends mainly on generic kernel helpers, UML shared glue, or host-side wrappers.
- Driver dependencies lean on the UML host abstraction layer (`os.h`, `um_malloc.h`, IRQ helpers, or logic-I/O helpers) rather than direct host syscalls alone.

## Integration Points
- Its closest integration surface is `sources/linux/arch/um/drivers/virt-pci.c`, which provides the corresponding declarations or implementation half for this file.

## Risks
- Interrupt and event ordering matter; races around pending state, suspension, or asynchronous wakeups would likely manifest as lost or duplicated work.

## Test/Build Signals
- There are no self-tests in the header itself; successful compilation of its includers is the main signal that its contract is still valid.
