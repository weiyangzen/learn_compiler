# Research: sources/linux/arch/x86/pci/olpc.c

## Purpose
`olpc.c` emulates PCI configuration headers for AMD Geode/CS5536 on OLPC XO-1 systems that deliberately avoid AMD’s VSA SMM-based PCI virtualization layer.

## Important APIs/data structures
- Large static header tables such as `lxnb_hdr`, `isa_hdr`, `ohci_hdr`, and `ehci_hdr`.
- `is_simulated()`: identifies northbridge/southbridge pseudo-PCI functions on bus 0.
- `hdr_addr()`: translates a config offset into either header data or BAR sizing masks.
- `pci_olpc_conf`: replacement `struct pci_raw_ops`.

## Control flow
Reads for simulated devices return values from static tables, with a BAR-probing mode that swaps in size-mask data after a write of `~0`. Writes mostly discard changes except for detecting BAR-size probes; non-simulated devices fall through to the standard type-1 accessor.

## Dependencies
It depends on `pci_direct_conf1` for real hardware devices, Geode detection via `is_geode_lx()`, and x86 raw PCI op replacement through `raw_pci_ops`.

## Integration points
This file replaces the normal config-space backend during OLPC init so the generic PCI core can enumerate on-chip functions as if firmware had virtualized them.

## Risks
The emulation is intentionally incomplete and assumes higher layers probe BARs in a conventional write-then-read pattern. Any driver depending on writable config bits beyond the modeled set could see mismatches.

## Test/build signals
Runtime signal is `PCI: Using configuration type OLPC XO-1`. Correctness is visible through successful enumeration of Geode pseudo-devices without VSA.
