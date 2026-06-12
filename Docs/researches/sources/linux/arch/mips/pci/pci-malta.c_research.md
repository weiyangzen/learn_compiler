# Research: sources/linux/arch/mips/pci/pci-malta.c

## Purpose
This file initializes PCI support for Malta-class MIPS evaluation boards across several system controllers: GT64120, Bonito64, and MSC/SOC-it variants. It decodes controller registers into Linux resource windows, sets offsets, applies hardware quirks, and registers the correct host bridge.

## Important APIs/data structures
- Resource/controller pairs for `bonito64`, `gt64120`, and `msc`.
- `mips_pcibios_init()`: platform initialization entry point.
- External `struct pci_ops` symbols `bonito64_pci_ops`, `gt64xxx_pci0_ops`, and `msc_pci_ops`.

## Control flow
`mips_pcibios_init()` switches on `mips_revision_sconid` to detect the active system controller. For GT64120 it first programs BAR4 for the internal register block, reads memory/I/O decode windows, chooses the wider memory window, validates the remap mask, computes resource bounds and offsets, and converts 36-bit register encodings. For Bonito it reads `BONITO_PCIMAP`, coalesces adjacent windows, and derives the memory window and offset. For MSC/SOC-it it reads CPU-to-PCI decode/mask/remap registers, sets memory/I/O resources, optionally mirrors them into IOCU GCR regions, resolves overlaps in favor of I/O, then selects that controller. After controller selection it sets `PCIBIOS_MIN_IO`, truncates the global resource bounds, assigns `io_map_base`, and registers the controller.

## Dependencies
- Board/system-controller register headers for GT64120, Bonito64, MSC01, and CPS IOCU support.
- External PCI ops implementations for each controller family.
- Generic MIPS PCI core registration.

## Integration points
- Called by Malta board setup code rather than a generic initcall in this file.
- Exposes host bridge resources to the common PCI layer through `register_pci_controller()`.
- Writes IOCU/GCR registers when available so PCI regions participate in coherence/targeting.

## Risks
- Hardware register interpretation is controller-specific and tightly encoded; mistakes in mask/remap handling would mis-map the entire bus.
- Several `BUG_ON()` checks guard unsupported discontiguous remap masks, so malformed firmware/controller state can crash the kernel.
- Overlap resolution between I/O and memory windows is heuristic and may hide part of the memory aperture.

## Test/build signals
- Runtime bring-up should respect the detected `mips_revision_sconid` and yield the corresponding resource windows.
- GT64120 path depends on firmware not having already fixed the BAR4 quirk.
- Correct I/O sizing is reflected in `ioport_resource.end`, while successful registration confirms that the derived decode windows were non-conflicting.
