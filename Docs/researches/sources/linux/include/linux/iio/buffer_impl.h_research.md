# Research: sources/linux/include/linux/iio/buffer_impl.h

## Purpose
This header defines the internal IIO buffer implementation interface used by buffer backends and the IIO core.

## Important APIs/Data Structures
`struct iio_buffer_access_funcs` is the backend callback table for store/read/remove/write, availability, updates, datum size, length, enable/disable, release, DMABUF attach/detach/enqueue, DMA device lookup, queue locking, modes, and flags. `struct iio_buffer` stores length, flags, bytes per datum, direction, access callbacks, scan mask, demux state, poll queue, watermark, attributes, attached/current buffer list nodes, kref, and DMABUF tracking. APIs include `iio_update_buffers()`, `iio_buffer_init()`, get/put, and DMABUF completion signaling.

## Control Flow
The IIO core initializes buffers, attaches them to devices, updates active buffer lists by tearing down and rebuilding state, invokes access callbacks for data movement and configuration, and reference-counts buffers until release.

## Dependencies
It includes sysfs, kref, UAPI IIO buffer definitions, and the public IIO buffer header when `CONFIG_IIO_BUFFER` is enabled.

## Integration Points
IIO core buffer management, kfifo/DMA/custom buffer implementations, sysfs buffer attributes, polling, scan demux, and DMABUF import/export paths use this internal contract.

## Risks
This is not for ordinary drivers; misuse can violate IIO core invariants. Callback optionality requires core-side checks. Reference counting, DMABUF mutexing, and active-list updates are concurrency-sensitive.

## Test/Build Signals
Build with `CONFIG_IIO_BUFFER` and buffer backends. Runtime signals include buffer enable/disable, sysfs length/watermark changes, poll/read/write, scan demux, get/put lifetime, and DMABUF completion.
