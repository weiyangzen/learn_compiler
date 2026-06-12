# Research: sources/linux/arch/mips/cobalt/pci.c

## Purpose
- Registers the GT64120-backed PCI host controller and its memory/I/O windows for Cobalt systems.

## Important APIs and Data Structures
- `cobalt_mem_resource` and `cobalt_io_resource` describe the PCI apertures.
- `cobalt_pci_controller` binds those resources to `gt64xxx_pci0_ops`, with the expected I/O offset and KSEG1-mapped base.
- `cobalt_pci_init()` calls `register_pci_controller()`.

## Control Flow
- Runs at `arch_initcall` time so PCI resources are available before later device probing.

## Dependencies
- Depends on generic MIPS PCI controller registration and the external GT64xxx PCI ops implementation.

## Integration Points
- Supplies the machine's PCI root complex to the generic PCI core.

## Risks
- Hardcoded aperture sizing assumes the standard GT64120 map; firmware or board quirks are not negotiated here.

## Test/Build Signals
- Successful PCI enumeration on Cobalt with `CONFIG_PCI` enabled is the main runtime signal.
