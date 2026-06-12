# Research: sources/linux/arch/mips/pci/pci-alchemy.c

## Purpose
Implements the Alchemy Au1500/Au1550 PCI host-controller driver, including config-space access, wired-TLB mapping of PCI config windows, suspend/resume state handling, and platform-driver registration.

## Important APIs/Data Structures
`struct alchemy_pci_context` is the central state object, containing the `pci_controller`, register base, wired-entry bookkeeping, suspend image, and board callback pointers. Main entry points are `alchemy_pci_probe`, `alchemy_pci_init`, `pcibios_map_irq`, and `pcibios_plat_dev_init`. `alchemy_pci_ops` exposes the config backend. Suspend/resume is implemented through `alchemy_pci_syscore_ops`.

## Control Flow
The config path validates the device number, clears status, asserts board-specific IDSEL if needed, computes type-0 or type-1 config addresses, then updates one wired TLB entry so a small virtual window points at the desired 36-bit PCI config page. Reads/writes happen through that virtual window, followed by status inspection and IDSEL deassertion. Probe-time initialization claims controller resources, enables the PCI clock, maps control and I/O regions, installs the wired config window, applies platform data to the config register, registers syscore suspend/resume hooks, and finally registers the PCI controller.

## Dependencies
Depends on Alchemy SoC headers, platform data (`struct alchemy_pci_platdata`), clock APIs, VM/TLB management helpers, syscore infrastructure, and generic PCI controller registration.

## Integration Points
This file is the full host-controller implementation for Alchemy-based boards. Board code supplies IRQ and optional IDSEL callbacks through platform data. Generic MIPS PCI code later uses `pcibios_map_irq` to call the stored board callback.

## Risks
The wired-TLB design is unusual and correctness-sensitive: resume must recreate the wired entry because firmware wipes TLB state, and config access can be used in atomic context so dynamic remapping is intentionally avoided. Resource ordering, clock control, and board callbacks all matter to bring-up.

## Test/Build Signals
Strong signals are successful probe and controller registration on Au1500/Au1550, working suspend/resume with restored PCI state, and correct enumeration of devices requiring off-chip IDSEL handling.
