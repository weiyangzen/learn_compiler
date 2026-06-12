# Research: sources/linux/arch/mips/pci/pci-sb1250.c

## Purpose
This file supplies PCI glue for Broadcom SiByte SB1250 systems. It maps the controller’s configuration and I/O spaces, decides whether the system is in PCI host or device mode, restricts disallowed config accesses, and registers the host bridge with firmware-assigned resources preserved.

## Important APIs/data structures
- `cfg_space`: remapped configuration-space aperture.
- `sb1250_bus_status`: bitmask tracking PCI-bus enablement, LDT enablement, and device mode.
- `sb1250_pci_can_access()`: policy check that hides forbidden devices/config cycles.
- `sb1250_pcibios_read()` / `sb1250_pcibios_write()`: config-space hooks for `sb1250_pci_ops`.
- `struct pci_controller sb1250_controller`.

## Control flow
`sb1250_pcibios_init()` runs during PCI initialization, sets `PCI_PROBE_ONLY` because firmware assigns resources, establishes minimum I/O/memory allocation thresholds, remaps the large configuration-space aperture, inspects system configuration to determine host versus device mode, verifies that the host bridge command register has bus mastering enabled, maps the PCI I/O region using match-bytes policy, optionally checks/enables the LDT bridge path, and finally registers the controller. Config-space reads/writes first validate alignment, then call `sb1250_pci_can_access()` to enforce bus/device visibility rules before reading or updating the 32-bit config aperture.

## Dependencies
- SB1250 system, bridge, and board headers.
- Linux console/TTY headers are present because this is old platform code, though they do not dominate the flow shown here.
- Generic MIPS PCI registration and `set_io_port_base()`.
- Optional `CONFIG_SIBYTE_HAS_LDT` support for HyperTransport/LDT behavior.

## Integration points
- Uses firmware state heavily, preserving bus numbering/resources through `PCI_PROBE_ONLY`.
- Shares generic BIOS hooks `pcibios_map_irq()` and `pcibios_plat_dev_init()` with trivial implementations.
- The controller and I/O map base feed directly into the common PCI scan path.

## Risks
- Large `ioremap()` apertures consume significant virtual space, noted explicitly in comments.
- Device mode hides most of bus 0; if platform status is misdetected, enumeration may appear empty.
- Initialization silently returns after printing a message when firmware failed to initialize the bus, which can look like missing hardware rather than a setup defect.
- Access permission logic is encoded against fixed bridge device numbers.

## Test/build signals
- Runtime output `PCI: Skipping PCI probe. Bus is not initialized.` is a key failure signal.
- Successful bring-up should show firmware-preserved resources and a working I/O port base mapped through the match-bytes aperture.
- Host/device mode behavior can be validated by observing which bus-0 devices are visible to config reads.
