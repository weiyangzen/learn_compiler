# Research: sources/linux/drivers/usb/gadget/function/u_uvc.h

## Purpose
This header defines option state for the USB Video Class gadget function, covering configfs and legacy descriptor configuration.

## Important APIs and Data Structures
`fi_to_f_uvc_opts()` converts a function instance to `struct f_uvc_opts`. `struct f_uvc_opts` stores streaming interval/maxpacket/maxburst, control and streaming interface numbers, function name, last unit ID, interrupt endpoint enable flag, descriptor pointer arrays for control and streaming at multiple speeds, default camera/processing/output descriptors, configfs-owned descriptor arrays, extension-unit list, string descriptor indexes, mutex/refcount, and a legacy-only streaming header pointer.

## Control Flow
Configfs allocation zero-initializes the options, sets default descriptor arrays, and lets users build extension units and streaming descriptors. Bind uses the selected descriptor pointer arrays to instantiate the UVC function. Legacy gadgets override descriptor pointers and may set `header` directly.

## Dependencies
The header depends on mutexes, USB composite, USB video descriptor definitions, configfs/list types used by descriptor groups, and the UVC function implementation.

## Integration Points
`f_uvc.c` and `uvc_configfs.c` consume this state to produce UVC control and streaming descriptors. `uvc.h` provides the runtime device/video structures that use the configured descriptors after bind.

## Risks
Descriptor pointer arrays have split ownership between configfs and legacy gadgets; touching configfs-only arrays from legacy code would be unsafe. Runtime-allocated streaming descriptor arrays must match the number and order expected by UVC descriptors. Interface IDs, unit IDs, and string indexes must remain synchronized.

## Test and Build Signals
Build signal is UVC gadget/configfs compilation. Runtime checks include configfs descriptor tree creation, host UVC enumeration at full/high/super speed, optional interrupt endpoint behavior, V4L2 device availability, video streaming using selected descriptors, and clean free of dynamic descriptor arrays.
