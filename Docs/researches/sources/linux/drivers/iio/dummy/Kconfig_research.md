# Research: sources/linux/drivers/iio/dummy/Kconfig

## Purpose
This Kconfig file defines configuration options for the IIO dummy driver family. It provides a software IIO example device, an event-generator helper, optional fake event support, and optional triggered-buffer support.

## Important APIs and Data Structures
The key symbols are `IIO_DUMMY_EVGEN`, `IIO_SIMPLE_DUMMY`, `IIO_SIMPLE_DUMMY_EVENTS`, and `IIO_SIMPLE_DUMMY_BUFFER`. The options select subsystem features such as `IRQ_SIM`, `IIO_BUFFER`, `IIO_TRIGGER`, `IIO_KFIFO_BUF`, and `IIO_TRIGGERED_BUFFER`.

## Control Flow
The menu depends on `IIO`. Selecting `IIO_SIMPLE_DUMMY` exposes nested options. Enabling events selects the fake event generator, while enabling buffers selects the IIO buffer and triggered-buffer infrastructure needed by `iio_simple_dummy_buffer.c`.

## Dependencies
`IIO_SIMPLE_DUMMY` depends on `IIO_SW_DEVICE`. Event generation depends indirectly on IRQ simulation through `select IRQ_SIM`. Buffer support selects the IIO buffer and trigger helpers.

## Integration Points
These symbols drive the conditional objects in the dummy Makefile and the compile-time `#ifdef CONFIG_IIO_SIMPLE_DUMMY_EVENTS` / `CONFIG_IIO_SIMPLE_DUMMY_BUFFER` sections in the dummy source and header files.

## Risks
The event helper is a hidden tristate selected by event support, so direct user configuration is not the main path. Optional feature symbols are `bool`, so their code is built into the dummy module when selected rather than separate modules.

## Test/Build Signals
Build matrix checks should include `IIO_SIMPLE_DUMMY` alone, with events, with buffers, and with both. Expected build outputs are `iio_dummy.o` and, when events are enabled, `iio_dummy_evgen.o`.
