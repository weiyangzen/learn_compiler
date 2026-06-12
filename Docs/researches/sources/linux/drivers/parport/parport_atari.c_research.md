# Research: sources/linux/drivers/parport/parport_atari.c

## Purpose

This file implements the low-level parport driver for the Atari built-in parallel port. It maps the Atari sound-chip and MFP registers onto generic parport data, control, status, direction, and IRQ operations.

## Important APIs/Data Structures

- `parport_atari_ops` is the `struct parport_operations` table for the Atari port.
- `this_port` tracks the single registered port for module exit.
- Data and strobe control are accessed through `sound_ym` register selections.
- Busy/IRQ status uses `st_mfp.par_dt_reg` and `IRQ_MFP_BUSY`.

## Control Flow

- `parport_atari_init()` checks `MACH_IS_ATARI`, configures the sound-chip port directions, sets STROBE high, configures MFP input and edge behavior, registers the parport, requests `IRQ_MFP_BUSY`, announces the port, and stores it globally.
- Data read/write functions select sound-chip register 15 while control read/write uses register 14 bit 5 for STROBE.
- Status reads expose only BUSY plus always-present SELECT and ERROR flags.
- `parport_atari_data_forward()` configures sound-chip port B as output; reverse mode is empty because the built-in port is output-only for data.
- `parport_atari_exit()` removes the port, frees the IRQ, and drops the reference.

## Dependencies

- Atari hardware and interrupt headers, including `sound_ym`, `st_mfp`, `MACH_IS_ATARI`, and `IRQ_MFP_BUSY`.
- Generic parport APIs and IEEE 1284 fallback operations.
- Local interrupt disabling around sound-chip register selection and access.

## Integration Points

- Built through `PARPORT_ATARI` and registered with `module_init()`/`module_exit()`.
- Uses the generic `parport_irq_handler` for MFP BUSY interrupts.
- Presents a parport operation table compatible with the shared parport core, even though reverse data is not implemented by the hardware.

## Risks

- The status interface is minimal, so generic IEEE 1284 fallback routines may see synthetic SELECT/ERROR and only real BUSY information.
- `parport_atari_data_reverse()` is empty, which limits reverse transfer modes despite operation callbacks being populated.
- Sound-chip register selection and data access must remain interrupt-protected to avoid races with other users of the chip.
- The module assumes a single Atari port through global `this_port`.

## Test/Build Signals

- Build signal: requires Atari architecture symbols and `PARPORT_ATARI`.
- Probe signal: successful initialization logs `Atari built-in port using irq`.
- Runtime signal: basic compatibility writes and BUSY interrupts are the primary functional checks; reverse IEEE 1284 reads are expected to be limited.
