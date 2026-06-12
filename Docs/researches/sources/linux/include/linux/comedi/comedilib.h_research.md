# Research: sources/linux/include/linux/comedi/comedilib.h

## Purpose
This header declares in-kernel convenience functions modeled after COMEDI library operations for opening devices and performing simple digital I/O queries/configuration.

## Important APIs/Data Structures
APIs include `comedi_open_from()`, `comedi_open()`, `comedi_close_from()`, `comedi_close()`, `comedi_dio_get_config()`, `comedi_dio_config()`, `comedi_dio_bitfield2()`, `comedi_find_subdevice_by_type()`, and `comedi_get_n_channels()`. The plain open/close wrappers pass `_RET_IP_` to the `_from` variants for caller tracking.

## Control Flow
Kernel code opens a COMEDI device by path, performs DIO configuration or bitfield operations against a subdevice/channel, queries subdevices or channel counts, then closes the device. The `_from` variants record the call site.

## Dependencies
It depends on `struct comedi_device` and COMEDI core implementation of the declared functions.

## Integration Points
It provides a simplified API layer for kernel users that need limited COMEDI access without interacting directly with `comedidev.h` internals.

## Risks
Open/close lifetime must be balanced. Return values from DIO operations must be checked, especially for invalid subdevice indices or unsupported channel configuration.

## Test/Build Signals
Build signal is successful symbol resolution from COMEDI library/core code. Runtime signals include valid device lookup by path, correct DIO configuration, and clean close accounting.
