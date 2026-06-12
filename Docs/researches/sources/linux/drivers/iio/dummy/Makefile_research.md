# Research: sources/linux/drivers/iio/dummy/Makefile

## Purpose
This Makefile defines object composition for the IIO dummy driver directory. It builds the simple dummy driver as a composite object and optionally adds event and buffer implementation files.

## Important APIs and Data Structures
The central build targets are `iio_dummy.o` and `iio_dummy_evgen.o`. `iio_dummy-y` always includes `iio_simple_dummy.o`; conditional additions pull in `iio_simple_dummy_events.o` and `iio_simple_dummy_buffer.o`.

## Control Flow
When `CONFIG_IIO_SIMPLE_DUMMY` is enabled, Kbuild emits `iio_dummy.o`. When `CONFIG_IIO_SIMPLE_DUMMY_EVENTS` or `CONFIG_IIO_SIMPLE_DUMMY_BUFFER` is enabled, their source objects are linked into that composite. When `CONFIG_IIO_DUMMY_EVGEN` is enabled, `iio_dummy_evgen.o` is built separately.

## Dependencies
The Makefile depends on Kconfig symbols from the same directory and Kbuild composite-object semantics.

## Integration Points
This file links the symbols declared in `iio_simple_dummy.h` to the optional implementation files and creates a separate event-generator module that exports IRQ helper symbols to the dummy events code.

## Risks
Configuration mismatches would appear as missing symbols if event stubs in the header and Makefile conditional objects diverge. Since events select `IIO_DUMMY_EVGEN`, the helper module should be available when event code is compiled.

## Test/Build Signals
Build checks should verify object composition for baseline dummy, events-only, buffer-only, and both optional features. The expected Kbuild output names are `iio_dummy` and `iio_dummy_evgen`.
