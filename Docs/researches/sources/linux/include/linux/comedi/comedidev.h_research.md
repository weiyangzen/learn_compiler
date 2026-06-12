# Research: sources/linux/include/linux/comedi/comedidev.h

## Purpose
This header is the kernel-internal COMEDI core contract for low-level data acquisition drivers, subdevices, asynchronous buffers, driver registration, and helper routines.

## Important APIs/Data Structures
Major structures are `comedi_subdevice`, `comedi_buf_page`, `comedi_buf_map`, `comedi_async`, `comedi_driver`, `comedi_device`, and `comedi_lrange`. It defines range macros, standard range tables, async event bits in `enum comedi_cb`, trigger validation helpers, buffer helpers, DIO helpers, firmware loading, I/O region helpers, device private-data allocation, and `module_comedi_driver()`.

## Control Flow
Low-level drivers register a `comedi_driver`, attach or auto-attach devices, allocate subdevices, fill instruction and async command callbacks, and use COMEDI buffer APIs to move samples. Async command flow tracks write, munge, and read counters in a ring buffer, raises events, wakes waiters, and cancels on end/error masks.

## Dependencies
It depends on DMA mapping, mutexes, spinlocks, rwsems, krefs, completions, `linux/comedi.h`, module infrastructure, firmware loading, I/O resources, and device core types.

## Integration Points
It integrates COMEDI char devices, bus-specific auto-config helpers, low-level board drivers, sysfs subdevices, DMA buffers, userspace ioctls, read/write file operations, and firmware callbacks.

## Risks
Attach/detach cleanup must tolerate partial initialization. Async buffer counters use modulo arithmetic and require strict ordering. Range-table helpers assume valid indices and specific table layout. Trigger test helpers intentionally mutate arguments while returning `-EINVAL`, matching COMEDI command-test convention.

## Test/Build Signals
Build signals include low-level COMEDI drivers compiling against callback signatures. Runtime signals include successful driver registration, device attach/detach, subdevice instruction handling, async buffer progress, event delivery, and clean resource release.
