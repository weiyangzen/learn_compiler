# Research: sources/linux/tools/iio/iio_generic_buffer.c

## Purpose

`iio_generic_buffer.c` configures an IIO buffer, reads scan data through a buffer fd, converts raw channel values using sysfs metadata, and prints samples.

## Important APIs and Data Structures

- `enum autochan` tracks whether channels should be auto-enabled and later disabled.
- `size_from_channelarray()` computes aligned scan size and fills per-channel byte locations.
- `print1byte()`, `print2byte()`, `print4byte()`, and `print8byte()` apply endian conversion, shift, mask, sign extension, scale, and offset.
- `enable_disable_all_channels()` toggles scan element `*_en` sysfs files.
- `cleanup()` disconnects triggers, disables buffers, and disables auto-enabled channels.
- `IIO_BUFFER_GET_FD_IOCTL` obtains a dedicated buffer fd.

## Control Flow

`main()` registers signal cleanup, parses device/trigger/buffer/channel options, resolves the IIO device and trigger, builds the channel array, optionally auto-enables channels and rebuilds metadata, validates the buffer directory, sets `trigger/current_trigger` unless triggerless mode is selected, opens `/dev/iio:deviceN`, obtains a buffer fd, writes buffer length and enable, allocates a scan buffer, then loops polling or sleeping, reading samples, and passing each scan to `process_scan()`. Error cleanup disables kernel state and frees memory.

## Dependencies

The tool depends on IIO sysfs buffer/scan-element layout, IIO chardev buffer fd ioctl, POSIX polling and file APIs, endian conversion helpers, and shared utilities in `iio_utils.c`.

## Integration Points

It is the buffer-capture example built by `tools/iio/Makefile`. It uses `iio_utils` for device lookup, trigger lookup, channel metadata, and sysfs writes.

## Risks

It modifies live sysfs state: triggers, buffer enable, length, and channel enables. Scan layout depends on power-of-two channel storage sizes and accurate `_type` metadata. The program handles allocation overflow for `scan_size * buf_len`, but unusual channel definitions may still be skipped if their byte width is unsupported.

## Test and Build Signals

Build success requires IIO buffer UAPI. Runtime success prints device and trigger numbers, optional channel enabling messages, and converted sample rows. Bounded tests can use `-c`; triggerless/eventless operation can be tested with `-g` and `-e` where supported.
