# Research: sources/linux/arch/mips/pci/pci-generic.c

## Purpose
This file supplies generic MIPS PCI BIOS helpers used by platforms that rely on the common host-bridge model rather than custom alignment logic. Its main job is to align resource allocations safely and optionally map I/O space into CPU virtual address space.

## Important APIs/data structures
- `pcibios_align_resource()`: architecture hook for adjusting I/O and memory resource start addresses during assignment.
- `pcibios_fixup_bus()`: bridge fixup hook that refreshes bridge base registers with `pci_read_bridge_bases()`.
- Optional `pci_remap_iospace()`: remaps a zero-based I/O resource to a CPU virtual base and calls `set_io_port_base()`.

## Control flow
During PCI resource assignment, the core calls `pcibios_align_resource()`. The function forces I/O starts away from problematic mirrored legacy VGA/ISA ranges, then defers to `host_bridge->align_resource` if the host bridge provided one. For memory resources it falls back to `pci_align_resource()`. `pcibios_fixup_bus()` simply refreshes bridge windows after discovery. If enabled in the build, `pci_remap_iospace()` validates that the logical resource starts at zero, remaps the physical window with `ioremap()`, and sets the global I/O port base.

## Dependencies
- Linux PCI core types and helpers such as `pci_find_host_bridge()`, `pci_align_resource()`, and `pci_read_bridge_bases()`.
- Optional `ioremap()` and `set_io_port_base()` when `pci_remap_iospace` is available.

## Integration points
- Used by generic PCI host-bridge paths on MIPS that do not override the alignment hook.
- Lets a `struct pci_host_bridge` override alignment policy through its `align_resource` callback.
- The `pci_remap_iospace()` helper is consumed by architectures/platforms that expose a remappable, zero-based I/O aperture.

## Risks
- The I/O alignment rule is intentionally coarse and may enlarge resource gaps on tightly constrained systems.
- `pci_remap_iospace()` rejects non-zero resource starts, so platforms that pass a translated resource here will fail with `-ENODEV`.
- The code assumes the host bridge pointer lookup from `dev->bus` is valid.

## Test/build signals
- Build presence is a signal that the platform uses the generic path rather than the older MIPS-specific implementation in `arch/mips/pci/pci.c`.
- Runtime success shows up as sane I/O allocations avoiding mirrored low-ISA aliases and as a valid I/O port base after remapping when that helper is used.
