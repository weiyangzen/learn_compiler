# Research: sources/linux/drivers/comedi/drivers/aio_aio12_8.c

## Purpose
- Implements a legacy Comedi ISA driver for ACCES I/O AIO12-8 family boards.
- Covers three variants through one file: AI+AO, AI-only, and AO-only.
- Exposes synchronous analog I/O plus a standard 8255 DIO block and one 8254 counter subdevice.

## Important APIs and Data Structures
- `struct aio12_8_boardtype`: declares whether a board variant has AI and/or AO capability.
- `aio_aio12_8_ai_read()`: programs the ADC control byte, waits for EOC, and munges bipolar data.
- `aio_aio12_8_ao_insn_write()`: enables DAC references and writes DAC values with readback caching.
- `aio_aio12_8_counter_insn_config()`: only reports clock-source information for the 8254 channels.
- `subdev_8255_io_init()` and `comedi_8254_subdevice_init()`: wire up standard DIO and counter subdevices.

## Control Flow
- `aio_aio12_8_attach()` requests the I/O region, allocates the 8254 object, and always creates four subdevices.
- The AI and AO subdevices are either fully populated or marked unused based on the selected board descriptor.
- AI reads clear the EOC latch by reading status, emit a control byte that also starts conversion, poll `AIO12_8_STATUS_ADC_EOC`, then read the sample and offset-munge bipolar results.
- AO writes enable the DAC reference and push raw 12-bit values into the chosen DAC register.
- The DIO and counter subdevices are standard helper-backed Comedi subdevices with no custom async logic.

## Dependencies
- Legacy Comedi attach/detach flow via `comedidev.h`.
- Standard 8255 and 8254 helpers from Comedi.
- No sibling helper files.

## Integration Points
- Attach-time board name selects which analog subdevices are active.
- The 8254 object is stored in `dev->pacer`, but this driver uses it as a user-facing counter rather than as an async acquisition pacer.
- DIO is entirely delegated to the generic 8255 helper.

## Risks
- The file labels the driver as experimental.
- The header comment explicitly states that only synchronous operations are supported; there is no command/IRQ path.
- Counter configuration support is minimal and mostly informational.
- Hardware interrupt-related registers are named but unused here, so future expansion would need fresh validation.

## Test/Build Signals
- Built as a legacy Comedi driver through `module_comedi_driver(aio_aio12_8_driver)`.
- The source labels the driver `Status: experimental`.
- Build requires Comedi legacy, 8255, and 8254 support.
