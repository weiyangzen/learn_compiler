# Research: sources/linux/tools/usb/ffs-test.c

## Purpose

`ffs-test.c` is a user-space FunctionFS source/sink gadget test program. It writes FunctionFS descriptors and strings to `ep0`, opens the bulk endpoints, and continuously validates host-to-device data while producing device-to-host data.

## Important APIs/Data Structures

`descriptors` and `strings` describe the FunctionFS interface; `struct thread` binds endpoint filenames to input/output callbacks; `descs_to_legacy()` converts v2 descriptors for older kernels; `ep0_init()`, `ep0_consume()`, `fill_in_buf()`, and `empty_out_buf()` are the main endpoint helpers.

## Control Flow

`main()` initializes `ep0`, writes descriptors and strings, opens `ep1` and `ep2`, starts worker threads for the data endpoints, then runs the `ep0` event loop in the main thread. The worker loop reads through the configured input callback and writes through the configured output callback until EOF or a non-retry error.

## Dependencies

The file depends on pthreads, POSIX file I/O, FunctionFS UAPI structures, USB descriptor constants, endian conversion, and FunctionFS FIFO ioctls.

## Integration Points

It integrates with a mounted FunctionFS instance containing `ep0`, `ep1`, and `ep2`; it is paired naturally with host-side USB test tools such as `testusb` or other bulk source/sink exercisers.

## Risks

Endpoint filenames are relative to the current directory, descriptor compatibility falls back only on `EINVAL`, and `PAT_PIPE` behavior depends on stdin/stdout blocking correctly. Data validation assumes the same pattern on the host side.

## Test/Build Signals

The source includes a direct build hint: compile with `cc -Wall -Wextra -g -o ffs-test ffs-test.c -lpthread`. Runtime signals are FunctionFS bind/enable/setup messages, clean thread joins, and absence of `bad OUT byte` validation errors.
