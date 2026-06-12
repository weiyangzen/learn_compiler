# Research: sources/linux/arch/mips/loongson2ef/common/pci.c

## Purpose
- Creates the common PCI controller definition and programs Loongson 2E/2F CPU-to-PCI windows.

## Important APIs/Data Structures
- `loongson_pci_mem_resource`, `loongson_pci_io_resource`, and `loongson_pci_controller` describe the host bridge resources passed to `register_pci_controller()`.
- `setup_pcimap()` programs `LOONGSON_PCIMAP`, BAR hit windows, deadlock workarounds, and optional CPU address-window routing toward PCI memory.

## Control Flow
- Initialization sets hardware translation windows, reserves legacy ISA I/O space by moving `PCIBIOS_MIN_IO`, then registers the MIPS PCI controller with the precomputed I/O map base.

## Dependencies
- Depends on `loongson_pci_ops`, address constants from `loongson.h`, and the generic MIPS PCI host-controller framework.

## Integration Points
- Called from `common/setup.c` and supplies the base PCI fabric used by southbridge emulation, serial ports, and board devices.

## Risks
- Window programming bugs can break both CPU PIO and PCI DMA; the deadlock and arbiter values are board assumptions rather than discoverable configuration.

## Test/Build Signals
- Expected runtime evidence is successful PCI enumeration plus correct legacy ISA I/O behavior for IDE or serial hardware.
