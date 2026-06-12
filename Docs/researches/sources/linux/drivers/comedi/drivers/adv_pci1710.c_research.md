# Research: sources/linux/drivers/comedi/drivers/adv_pci1710.c

## Purpose
- Implements the Comedi PCI driver family for Advantech PCI-1710/1710HG/1711/1713/1731 multifunction boards.
- Exposes AI on every board, optional AO on most boards, plus DI/DO/counter support on boards other than the PCI-1713.
- Supports synchronous AI reads and IRQ-driven command acquisition.

## Important APIs and Data Structures
- `struct boardtype`: captures board-specific AI ranges and whether AO, PCI-1711 quirks, or PCI-1713 quirks apply.
- `struct pci1710_private`: stores control-register state, mux scan limits, validated chanlist segment length, AO range bits, and per-scan channel expectations.
- `pci1710_ai_check_chanlist()`: accepts only continuous/repeating scan segments and tracks the segment length.
- `pci1710_ai_setup_chanlist()`: writes per-channel gain/reference configuration and records expected channel tags.
- `pci1710_ai_cmd()` and `pci1710_irq_handler()`: implement timer- or external-triggered acquisition and choose between FIFO-half-full vs every-sample wakeups.
- `pci1710_counter_insn_config()`: exposes user control of the remaining 8254 clock source.

## Control Flow
- `pci1710_auto_attach()` selects the board type from PCI IDs, enables the PCI device, allocates the shared 8254 pacer, and creates a board-dependent subdevice layout.
- `pci1710_reset()` disables triggers/interrupts, clears FIFO state, resets AO outputs where present, and clears digital outputs.
- Synchronous AI uses `pci1710_ai_insn_read()`: enable software trigger, clear FIFO/IRQ state, program a one-entry chanlist, trigger conversions, poll for data, verify channel tags, and disable software trigger again.
- Command validation in `pci1710_ai_cmdtest()` is intentionally narrow: `scan_begin_src` is always `TRIG_FOLLOW`; conversions are timer- or externally-triggered; stop is count or none.
- `pci1710_ai_cmd()` writes the chanlist, clears state, enables IRQs, optionally sets up a staged external-start transition, and starts the pacer for `TRIG_NOW`.
- `pci1710_irq_handler()` either switches from initial external-start mode into the normal pacer mode or drains samples via `pci1710_handle_every_sample()` / `pci1710_handle_fifo()`.

## Dependencies
- PCI integration through `comedi_pci.h`.
- Shared pacer/counter support through `comedi_8254.h`.
- Local inclusion of `amcc_s5933.h`, although this file’s logic is centered on the board registers and Comedi helpers rather than AMCC helper calls.

## Integration Points
- BAR2 hosts the AI/AO/DIO/timer register block.
- The AI subdevice becomes `dev->read_subdev` when the IRQ request succeeds.
- The user counter subdevice shares the same 8254 object as the AI pacer; counters 1 and 2 are marked busy because the driver reserves them internally.
- AO range writes update both the DAC reference control register and Comedi’s software readback cache.

## Risks
- The file explicitly notes that PCI-1710 and PCI-1710HG cannot be distinguished by plain PCI device ID and rely on subsystem IDs.
- Chanlist validation is strict: scans must be continuous and may only repeat a validated segment.
- Non-PCI1713 boards trust the upper nibble of each sample as a hardware channel tag; a mismatch is treated as data dropout.
- `CMDF_WAKE_EOS` changes interrupt behavior from FIFO batching to per-sample handling, which can increase IRQ load.
- The PCI-1713 lacks some of the normal sample-tag and DIO/counter behavior, so feature parity across the board family is intentionally uneven.

## Test/Build Signals
- Built as a PCI Comedi driver through `module_comedi_pci_driver(adv_pci1710_driver, adv_pci1710_pci_driver)`.
- The source labels the driver `Status: works`.
- Build requires Comedi PCI and 8254 support and a kernel configuration that includes the relevant subsystem IDs.
