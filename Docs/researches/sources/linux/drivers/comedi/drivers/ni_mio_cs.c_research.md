# Research: sources/linux/drivers/comedi/drivers/ni_mio_cs.c

## Purpose

`ni_mio_cs.c` is the PCMCIA wrapper for NI DAQCard E-series devices in Comedi. It contributes the DAQCard board table, handles PCMCIA-specific I/O and IRQ acquisition, and then delegates almost all functional device behavior to the shared `ni_mio_common.c` core.

## Important APIs and data structures

- `ni_boards[]` is the local board catalog. Each entry describes a DAQCard model using device ID, analog input/output capabilities, FIFO depth, gain table, timing limits, and calibration DAC configuration.
- `ni_getboardtype()` matches `pcmcia_device.card_id` against `ni_boards[]` and returns the associated `struct ni_board_struct`.
- `mio_pcmcia_config_loop()` probes possible 16-bit I/O windows from `0x000` through `0x3e0` in `0x20` increments until `pcmcia_request_io()` succeeds.
- `mio_cs_auto_attach()` is the main Comedi attach path. It selects the board, enables the PCMCIA device, requests an IRQ using `ni_E_interrupt`, allocates `ni_private`, and calls `ni_E_init()`.
- `driver_ni_mio_cs` and `ni_mio_cs_driver` connect the Comedi layer to the PCMCIA probe/remove lifecycle.

## Control flow

Probe begins with the PCMCIA driver’s `cs_attach()`, which delegates to `comedi_pcmcia_auto_config()`. That leads to `mio_cs_auto_attach()`. The attach function resolves the board descriptor, requests I/O resources through `comedi_pcmcia_enable()` plus `mio_pcmcia_config_loop()`, stores the resulting base address in `dev->iobase`, and requests the IRQ line with the shared MIO interrupt handler.

After bus resources are in place, the wrapper allocates driver-private state through `ni_alloc_private()` and invokes `ni_E_init(dev, 0, 1)`. From that point onward, subdevice construction, command processing, routing, and runtime interrupt handling come from the included `ni_mio_common.c` implementation. Detach reverses only the wrapper-owned pieces: `mio_cs_detach()` calls `mio_common_detach()` and then disables the PCMCIA device.

## Dependencies

- PCMCIA/Comedi glue from `comedi_pcmcia.h`, including `comedi_pcmcia_auto_config()`, `comedi_pcmcia_enable()`, and `comedi_pcmcia_disable()`.
- PCMCIA resource APIs such as `pcmcia_request_io()` and `pcmcia_request_irq()`.
- Shared NI MIO implementation from the textual include of `ni_mio_common.c`.
- `ni_stc.h` and `comedi_8255.h` are pulled in before including the common file so the shared implementation has the required register and optional DIO declarations.

## Integration points

- The file integrates directly with `ni_mio_common.c` by including it and by passing DAQCard-specific `struct ni_board_struct` metadata into `ni_E_init()`.
- It exports a Comedi driver named `ni_mio_cs` and a matching PCMCIA device table, so the kernel can bind supported DAQCard IDs to this wrapper.
- Runtime interrupts are not handled locally; the wrapper installs `ni_E_interrupt` from the shared core.
- Device capabilities such as soft calibration, DIO shape, or EEPROM access are inherited entirely from the common initializer based on the selected board descriptor.

## Risks

- The I/O window search is brute-force and depends on one of the probed base addresses being accepted; failures reduce to `-ENODEV` with little local diagnostics.
- This wrapper assumes the shared core can operate in PIO mode (`dev->iobase` only). Any future change in `ni_mio_common.c` that tightens MMIO assumptions could break PCMCIA support.
- Board comments note that some device specifications are known to be incorrect, which means capability metadata may not perfectly reflect hardware behavior.
- Cleanup relies on the common detach logic plus PCMCIA disablement; resource symmetry is straightforward, but runtime correctness still depends on the included shared code.

## Test/build signals

- The file is a complete module translation unit because it registers `module_comedi_pcmcia_driver(driver_ni_mio_cs, ni_mio_cs_driver)`.
- Its build shape depends on textual inclusion of `ni_mio_common.c`; that means compile errors or behavior changes in the common file surface here immediately.
- The module metadata and PCMCIA ID table show explicit support for five DAQCard variants, which is the clearest local signal of intended hardware coverage.
- The status comment says `works`, but there are no local self-tests or diagnostics beyond normal probe/attach failures.
