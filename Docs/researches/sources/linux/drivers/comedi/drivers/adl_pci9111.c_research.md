# Research: sources/linux/drivers/comedi/drivers/adl_pci9111.c

## Purpose
- Implements the Comedi PCI driver for the ADLink PCI-9111HR multifunction board.
- Exposes analog input, analog output, digital input, and digital output subdevices.
- Supports asynchronous analog-input commands only when an IRQ is available.

## Important APIs and Data Structures
- `struct pci9111_private_data`: stores the PLX9052 local-control base, scan-delay bookkeeping, and a FIFO bounce buffer.
- `pci9111_ai_do_cmd_test()`: validates trigger combinations and the constrained chanlist format.
- `pci9111_ai_do_cmd()`: programs channel scan range, pacer timing, FIFO mode, and PLX interrupt routing.
- `pci9111_interrupt()`: services FIFO-half-full interrupts and terminates count-based acquisitions.
- `comedi_8254_io_alloc()`, `comedi_8254_cascade_ns_to_timer()`, and `comedi_8254_pacer_enable()`: provide the single hardware pacer.
- `plx9050_interrupt_control()` and `pci9111_interrupt_source_set()`: bridge board-local interrupts to PCI interrupts.

## Control Flow
- `pci9111_auto_attach()` enables PCI resources, maps BAR1/BAR2, allocates the 8254 pacer, optionally requests the IRQ, and creates 4 subdevices.
- Synchronous AI reads use `pci9111_ai_insn_read()`: program channel/range, reset FIFO, issue software triggers, wait for EOC through `comedi_timeout()`, then munge raw samples into Comedi format.
- Asynchronous AI commands go through `pci9111_ai_do_cmd_test()` and `pci9111_ai_do_cmd()`: the chanlist must be consecutive starting at channel 0, with uniform range and reference.
- Command execution selects timer- or external-triggered conversion, resets FIFO, enables PLX interrupts, and tracks scan padding through `scan_delay`.
- `pci9111_interrupt()` verifies the PLX source, detects FIFO overflow, drains half-full batches with `pci9111_handle_fifo_half_full()`, and signals `COMEDI_CB_EOA` for finite scans.
- `pci9111_detach()` resets trigger state before `comedi_pci_detach()`.

## Dependencies
- Kernel PCI and IRQ plumbing through `comedi_pci.h`.
- Comedi 8254 pacer support through `comedi_8254.h`.
- PLX9052 register definitions from `plx9052.h`.
- Standard Comedi helpers such as `comedi_alloc_subdevices()`, `comedi_dio_update_state()`, and `comedi_buf_write_samples()`.

## Integration Points
- BAR1 is used for PLX9052 local interrupt control; BAR2 is used for the board register block.
- The analog-input subdevice becomes `dev->read_subdev` only when the IRQ request succeeds.
- Userspace Comedi command semantics are tightly coupled to this driver’s chanlist restrictions and single-pacer timing model.
- AO uses Comedi readback storage instead of reading the hardware DAC state back.

## Risks
- The file marks the driver as experimental and carries TODOs for broader testing and PCI-9111DG support.
- Async AI only supports chanlists that start at channel 0 and increase consecutively; external multiplexers are explicitly unimplemented.
- There is only one timer resource, so `scan_begin_arg` is forced into a multiple of `chanlist_len * convert_arg`.
- FIFO overflow is treated as an error after data may already have been lost.
- Behavior depends on PLX interrupt wiring; if the IRQ cannot be requested, command-based AI disappears entirely.

## Test/Build Signals
- Built as a PCI Comedi driver through `module_comedi_pci_driver(adl_pci9111_driver, adl_pci9111_pci_driver)`.
- The file advertises `Status: experimental` and includes explicit “Really test implemented functionality” TODOs.
- Successful build requires the PLX9052 helper header and Comedi PCI/8254 support.
