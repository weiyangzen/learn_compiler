# Research: sources/linux/sound/soc/sof/intel/atom.h

## Purpose
This header defines the Atom SOF memory map, peripheral offsets, BAR indices, panic helpers, and exported shared Atom operation prototypes. It is the interface between Atom platform descriptors and the Atom endpoint implementation.

## Important APIs/Data Structures
Important constants include IRAM, DRAM, SHIM, mailbox, exception, DMAC, and SSP offsets and sizes; `DSP_BAR`, `PCI_BAR`, and `IMR_BAR`; `STACK_DUMP_SIZE`; `PCI_BAR_SIZE`; and `PANIC_OFFSET(x)`. Function prototypes expose interrupt handling, IPC send, mailbox/window lookup, DSP run/reset/dump, machine selection, machine parameter setup, and the `atom_dai` array.

## Control Flow
The header itself has no runtime flow. It establishes the compile-time contract used by `atom.c`, `byt.c`, and other Atom consumers: platform files can install callbacks without knowing each helper implementation detail, while Atom common code can use a stable offset layout.

## Dependencies
The declarations assume SOF core types such as `struct snd_sof_dev`, `struct snd_sof_ipc_msg`, `struct snd_soc_acpi_mach`, and `struct snd_soc_dai_driver` are visible through includers. Register bit definitions are separate in `shim.h`; this header focuses on memory-region layout and API declarations.

## Integration Points
`byt.c` consumes the offsets for debugfs maps and mailbox setup, installs `atom_*` callbacks in its operation tables, and references `atom_dai`. `atom.c` exports the declared functions in the `SND_SOC_SOF_INTEL_ATOM_HIFI_EP` namespace.

## Risks
The offset constants encode hardware layout and must match firmware and ACPI resource mappings. A wrong SHIM or mailbox size can corrupt register access or panic dump collection. `PANIC_OFFSET()` assumes the panic address encoding uses bits 47:32, so firmware/ABI changes would require a matching update.

## Test/Build Signals
Compile-time signals are successful builds of Atom consumer files with no missing prototypes. Runtime validation comes indirectly through Atom IRQ, mailbox, debugfs, and panic dump paths using these offsets correctly.
