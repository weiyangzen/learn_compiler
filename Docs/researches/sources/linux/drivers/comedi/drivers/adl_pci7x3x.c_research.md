# Research: sources/linux/drivers/comedi/drivers/adl_pci7x3x.c

## Purpose
This driver supports several ADLINK isolated digital I/O boards in the PCI-723x and PCI-743x families. It creates board-specific combinations of DI, DO, and optional interrupt-capable DI subdevices.

## Important APIs/Data Structures
- `struct adl_pci7x3x_boardinfo`: per-board subdevice count, DI channels, DO channels, and IRQ-capable input count.
- `struct adl_pci7x3x_dev_private_data`: stores PLX9052 local configuration register base and cached interrupt-control bits.
- `struct adl_pci7x3x_sd_private_data`: per-IRQ-subdevice state for command-running status and port offset.
- Async IRQ path: `process_irq()`, `adl_pci7x3x_interrupt()`, `adl_pci7x3x_asy_cmdtest()`, `adl_pci7x3x_asy_cmd()`, `adl_pci7x3x_asy_cancel()`.
- Plain I/O path: `adl_pci7x3x_di_insn_bits()`, `adl_pci7x3x_do_insn_bits()`, `adl_pci7x3x_dirq_insn_bits()`, `adl_pci7x3x_reset()`.

## Control Flow
Attach resolves the board descriptor, allocates device-private state, enables PCI, maps BAR2 as digital-I/O space and BAR1 as PLX9052 control space, resets interrupt state, and optionally requests an IRQ when the board supports interrupt lines. It then allocates the configured number of subdevices and fills them in sequence: up to two DI subdevices, up to two DO subdevices, and zero to two single-channel IRQ-backed DI subdevices for PCI-7230.

The async IRQ subdevices are special. Each gets a small private structure with a command-running flag and the register offset to sample. Starting a command enables either PLX local interrupt 1 or 2 in the cached bridge control word and marks the subdevice as running. The IRQ handler checks PLX interrupt status, clears pending interrupt flags via the board I/O space, then routes interrupt processing to subdevice 2 or 3 as appropriate. `process_irq()` reads the current DI register value, writes one sample if the command is active, and calls `comedi_handle_events()`.

## Dependencies
- Comedi PCI and async frameworks.
- PLX9052 bridge definitions from `plx9052.h`.
- Linux IRQ and spinlock APIs.

## Integration Points
This driver combines ordinary DI/DO subdevices with small async DI subdevices that reflect hardware interrupt-capable lines. It demonstrates a split-resource design where PLX bridge registers live in one BAR and digital I/O data live in another.

## Risks
- The source explicitly says only PCI-7230 interrupts are currently supported even though some other boards have hardware interrupt capability.
- For 16-channel DO on PCI-7230, output data are duplicated into both halves of a 32-bit register; that quirk is hardware-specific and easy to break.
- Each interrupt subdevice uses the same DI register offset, so userspace interpretation depends on board layout rather than unique data sources.

## Test/Build Signals
- Board descriptors provide a clear expected subdevice layout per model and are the best attach-time validation reference.
- Async testing should focus on PCI-7230 because that is the only interrupt path explicitly implemented.
- Successful bridge interrupt enable and clear behavior is the main hardware integration signal.
