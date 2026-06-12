# Research: sources/linux/arch/mips/include/asm/pci.h

## Purpose
`pci.h` defines the interface between MIPS board-specific PCI host-controller code and the common MIPS/Linux PCI layer. It describes controller registration, OF range loading, domain behavior, and a few architecture-wide PCI conventions.

## Important APIs/data structures
- `struct pci_controller` represents a top-level host bridge/channel. It stores bus linkage, OF node, `pci_ops`, memory and I/O resources plus offsets, optional bus-number hooks, and domain metadata.
- `register_pci_controller()` is the main board-to-core registration API.
- `pcibios_map_irq()` and `pcibios_plat_dev_init()` are board/platform extension points.
- `pci_load_of_ranges()` loads host ranges from DT when `CONFIG_OF` is enabled.
- `set_pci_need_domain_info()` and `pci_proc_domain()` manage domain-number exposure depending on PCI domain configuration.
- Architecture constants include `PCIBIOS_MIN_IO`, `PCIBIOS_MIN_MEM`, `PCIBIOS_MIN_CARDBUS_IO`, and `HAVE_PCI_MMAP`.

## Control flow
- This header contains only light inline policy:
  - `pcibios_assign_all_busses()` always returns `1`, telling common PCI scan code to assign bus numbers itself.
  - `pci_load_of_ranges()` becomes a no-op without OF support.
  - `set_pci_need_domain_info()` and `pci_proc_domain()` vary behavior based on domain configuration options.
- Real enumeration and mapping flow is implemented by board code and common PCI code that consume these declarations.

## Dependencies
- Includes Linux PCI-adjacent resource, list, OF, scatterlist, slab, and IO headers.
- Depends on kernel config switches such as `CONFIG_PCI_DRIVERS_LEGACY`, `CONFIG_OF`, and PCI domain options.

## Integration points
- Board support packages instantiate `struct pci_controller` and register them before PCI scanning.
- Device-tree-enabled platforms use `pci_load_of_ranges()` to translate firmware-described windows into controller resources.
- Octeon-specific PCI code layers additional behavior via `pci-octeon.h`.

## Risks
- The controller structure is a live ABI between board code and the common PCI layer, so field misuse can break enumeration or resource translation.
- Domain reporting behavior changes with config options, which can surprise user space or procfs consumers.
- The comment history suggests legacy compatibility concerns remain embedded in the interface.

## Test/build signals
- This header is exercised by MIPS PCI host-controller builds and board support code.
- No PCI enumeration or kernel build was run for this task.
