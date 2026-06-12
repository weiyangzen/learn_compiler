# Research: sources/linux/drivers/comedi/drivers/pcmmio.c

## Purpose
`pcmmio.c` implements a multifunction PC/104 driver for the Winsystems PCM-MIO. It combines synchronous 16-bit analog input and output with two 24-bit DIO banks, and it adds a command-driven edge-detect interrupt facility for the first DIO bank.

## Important APIs and Data Structures
- `struct pcmmio_private` contains two spinlocks and the interrupt state (`enabled_mask` and `active`). One lock protects paged WS16C48 register-bank selection, and the other protects interrupt-command state.
- `pcmmio_dio_write()` and `pcmmio_dio_read()` abstract the board's paged DIO register model and ensure page changes are serialized.
- The DIO command path uses `pcmmio_start_intr()`, `pcmmio_stop_intr()`, `pcmmio_handle_dio_intr()`, `pcmmio_cmd()`, `pcmmio_cmdtest()`, `pcmmio_cancel()`, and `pcmmio_inttrig_start_intr()`.
- Analog paths are `pcmmio_ai_insn_read()` and `pcmmio_ao_insn_write()`, each with matching EOC polling helpers.

## Control Flow
- `pcmmio_attach()` reserves the full 32-byte register window, allocates private state, clears DIO outputs and paged registers with `pcmmio_reset()`, optionally requests an IRQ and programs the board's interrupt-routing register, then creates four subdevices.
- AI reads program an LTC1859 command byte, perform a dummy conversion to flush the pipelined serial ADC interface, and then run the requested number of conversions, applying bipolar offset munging when needed.
- AO writes first program the per-channel span on the proper LTC2704 device, wait for readiness, then stream each requested code and update readback state.
- DIO immediate mode treats outputs as inverted open-drain-like sinks: `insn_bits` inverts the desired state for hardware writes and inverts live hardware reads back into logical channel values.
- DIO interrupt command mode programs polarity and enable masks for selected channels in paged WS16C48 registers; the ISR reads and clears the triggered bitmask and then remaps triggered hardware channels into chanlist-relative bit positions before writing samples to the Comedi buffer.

## Dependencies
- Uses core Comedi, Linux IRQ handling, and careful spinlock usage because page selection and interrupt state are shared resources.
- Hardware-specific behavior is encoded directly for two ADCs, two DACs, and the WS16C48 DIO controller.

## Integration Points
- Subdevice 2 is the only bank with command/interrupt support; subdevice 3 remains immediate-only even though both share the same low-level DIO read/write helpers.
- If an IRQ is configured, attach also programs the board's resource-routing register so DIO interrupts are delivered on the selected line.
- The command API uses `TRIG_NOW` or `TRIG_INT` starts and interprets `CR_RANGE` or `CR_AREF` bits in chanlist entries as edge-polarity selectors.

## Risks
- The source comments explicitly say the interrupt support is untested.
- `PCMMIO_PAGE_MASK` is defined in terms of `PCMUIO_PAGE(3)`, which appears to be a misspelled macro name; it is unused in this file, but it is still a latent correctness risk if future code relies on it.
- Analog I/O is synchronous only despite hardware potential for streaming, so users expecting buffered analog commands will not find them here.

## Test and Build Signals
- The file shows careful initialization of resource-enable registers for both ADC and DAC devices, which is a useful runtime health signal.
- IRQ bring-up success, correct edge-trigger masks, and successful paged-register access are the main integration checkpoints because no in-tree tests exist.
