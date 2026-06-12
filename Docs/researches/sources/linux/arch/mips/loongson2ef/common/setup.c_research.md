# Research: sources/linux/arch/mips/loongson2ef/common/setup.c

## Purpose
- Supplies the Loongson 2E/2F write-buffer flush hook and triggers common PCI host initialization during memory setup.

## Important APIs/Data Structures
- `wbflush_loongson()` is a tiny `sync`-based implementation assigned to the exported `__wbflush` function pointer.
- `plat_mem_setup()` delegates directly to `loongson2ef_pcibios_init()`.

## Control Flow
- There is almost no branching: the file installs the flush primitive and lets generic platform setup call into PCI initialization early.

## Dependencies
- Relies on MIPS write-buffer semantics and the PCI initialization code in `common/pci.c`.

## Integration Points
- Connects generic MIPS platform setup with Loongson-specific host bridge bring-up.

## Risks
- If the flush hook is insufficient for the CPU implementation, ordered MMIO assumptions elsewhere may fail under load.

## Test/Build Signals
- The compile signal is symbol export; runtime validation is mostly indirect through stable MMIO and PCI behavior.
