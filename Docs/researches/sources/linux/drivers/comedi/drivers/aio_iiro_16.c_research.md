# Research: sources/linux/drivers/comedi/drivers/aio_iiro_16.c

## Purpose
- Implements a legacy Comedi ISA driver for the ACCES I/O 104-IIRO-16 isolated-input/relay-output board.
- Exposes one 16-bit relay-output subdevice and one 16-bit isolated-input subdevice.
- Optionally adds asynchronous change-of-state interrupt reporting for the input subdevice.

## Important APIs and Data Structures
- `aio_iiro_16_read_inputs()`: collects the two 8-bit input ports into one 16-bit sample.
- `aio_iiro_16_cos()`: IRQ handler that packages status bits and current inputs into one 24-bit sample.
- `aio_iiro_enable_irq()`: board-specific enable/disable sequence for change-of-state IRQs.
- `aio_iiro_16_cos_cmdtest()`, `aio_iiro_16_cos_cmd()`, and `aio_iiro_16_cos_cancel()`: expose the simple async DI command interface.
- `aio_iiro_16_do_insn_bits()` and `aio_iiro_16_di_insn_bits()`: implement relay-output and direct-input access.

## Control Flow
- `aio_iiro_16_attach()` requests the I/O region, disables IRQs by default, optionally requests a valid ISA IRQ line, and allocates two subdevices.
- The DO subdevice snapshots the initial relay state from hardware during attach.
- The DI subdevice is always readable synchronously and becomes `dev->read_subdev` with `SDF_CMD_READ | SDF_LSAMPL` when an IRQ is available.
- Async command start simply enables board IRQ generation; cancel disables it.
- On each interrupt, `aio_iiro_16_cos()` verifies that IRQ reporting is enabled, reads the change/status bits and current DI state, writes one packed sample to the Comedi buffer, and signals events.

## Dependencies
- Legacy Comedi attach/detach infrastructure from `comedidev.h`.
- Standard kernel IRQ APIs.
- No sibling helper dependencies.

## Integration Points
- Valid IRQ lines are filtered in software to the board-supported ISA set.
- Async sample format mixes status/control bits with live input state, so consumers need driver-specific unpacking logic.
- Relay outputs are writeable and readable through software state, not through a dedicated hardware readback API beyond attach-time initialization.

## Risks
- The file labels the driver as experimental.
- Async input reporting only works when a supported IRQ line is wired and successfully requested.
- The packed interrupt sample format is non-obvious and easy to misinterpret without the file header.
- There is no finer-grained event selection; any enabled change-of-state IRQ produces a full input/status sample.

## Test/Build Signals
- Built as a legacy Comedi driver through `module_comedi_driver(aio_iiro_16_driver)`.
- The source labels the driver `Status: experimental`.
- Successful build requires only legacy Comedi and generic IRQ support.
