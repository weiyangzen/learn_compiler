# Research: sources/linux/drivers/media/usb/pwc/Makefile

## Purpose
This Makefile describes how the PWC driver object is assembled from its implementation and table files.

## Important APIs/data structures
It sets `pwc-objs` to include interface, miscellaneous, control, V4L2, uncompression, decoder, and codec-table objects: `pwc-if.o`, `pwc-misc.o`, `pwc-ctrl.o`, `pwc-v4l.o`, `pwc-uncompress.o`, `pwc-dec1.o`, `pwc-dec23.o`, `pwc-kiara.o`, and `pwc-timon.o`.

## Control flow
There is no runtime flow. Kbuild combines the listed objects into `pwc.o` when `CONFIG_USB_PWC` is enabled.

## Dependencies
The Makefile depends on the Kconfig symbol `CONFIG_USB_PWC` and on all listed source files compiling successfully with shared definitions from `pwc.h` and the decoder/table headers.

## Integration points
This is the build integration point for all PWC sources in the listed subset. `pwc-nala.h` is not a separate object; it is included into `pwc-ctrl.c`.

## Risks
Omitting `pwc-kiara.o` or `pwc-timon.o` would leave external codec tables undefined. Omitting `pwc-dec23.o` or `pwc-uncompress.o` would break compressed-frame output. Object order is simple but all symbols must match the declarations in headers.

## Test/build signals
The primary signal is successful creation of `pwc.o` under `CONFIG_USB_PWC`. Link failures around `pwc_ioctl_ops`, codec tables, or decompressor functions indicate Makefile/object-list drift.
