# Research: sources/linux/drivers/comedi/drivers/ni_daq_dio24.c

## Purpose
This file is a very thin PCMCIA wrapper that turns the NI DAQ-Card DIO-24 into a standard 8255-based Comedi digital I/O subdevice. Almost all device behavior is delegated to the generic 8255 helper.

## Important APIs/data structures
- `dio24_auto_attach()` enables the PCMCIA function, records the I/O base, allocates one subdevice, and initializes it with `subdev_8255_io_init()`.
- `driver_dio24` and `dio24_cs_driver` connect the Comedi driver to the PCMCIA probe/remove path.

## Control flow
- PCMCIA probe calls `comedi_pcmcia_auto_config()`.
- Comedi auto-attach enables the card, allocates one subdevice, and returns the result of `subdev_8255_io_init()`.
- Detach is entirely handled by `comedi_pcmcia_disable()`.

## Dependencies
- Depends on `comedi_pcmcia.h` for resource management.
- Depends on `comedi_8255.h` for the actual I/O implementation.
- Uses no additional local helper files.

## Integration points
- Registered as both a Comedi driver and a PCMCIA driver under `ni_daq_dio24`.
- Device functionality is whatever the generic 8255 subdevice provides; this file contributes only transport and resource setup.

## Risks
- Because behavior is delegated almost completely, any board-specific quirks beyond plain 8255 semantics are invisible here.
- There is no custom validation or reset logic; successful operation assumes the generic 8255 layout matches the hardware exactly.

## Test/build signals
- Build signal: minimal PCMCIA module with one manufacturer/card ID.
- Runtime signal: attach succeeds if the PCMCIA function can be enabled and the 8255 subdevice initializes.
- No in-file tests exist; verification reduces to whether the generic 8255 read/write/direction paths work on the card.
