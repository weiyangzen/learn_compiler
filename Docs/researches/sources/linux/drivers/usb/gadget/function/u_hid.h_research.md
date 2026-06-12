# Research: sources/linux/drivers/usb/gadget/function/u_hid.h

## Purpose
This header defines option state and global setup/cleanup entry points for the USB HID gadget function.

## Important APIs and Data Structures
`struct f_hid_opts` embeds a USB function instance and stores HID instance properties: minor number, subclass, protocol, whether to omit an OUT endpoint, report length, report descriptor pointer/length/allocation ownership, polling interval, and whether the interval was user-specified. `lock` and `refcnt` protect configfs mutation and instance lifetime. `ghid_setup()` and `ghid_cleanup()` manage global HID gadget character-device resources.

## Control Flow
The HID function allocates options, configfs fills descriptor/protocol fields, global setup allocates the requested count of HID minors, and function bind uses the option values to create descriptors/endpoints and expose the HID device.

## Dependencies
The header depends on USB composite declarations and the HID function implementation that defines the character-device and report handling paths.

## Integration Points
`f_hid.c` consumes this struct for configfs-created HID functions. Composite gadget setup code calls `ghid_setup()` before exposing HID minors and `ghid_cleanup()` during module removal or failure unwinding.

## Risks
Report descriptor ownership is explicit through `report_desc_alloc`, so free paths must match allocation source. Changing report length, descriptor, or endpoint policy while referenced would break host-visible descriptors. Interval handling must distinguish defaults from user-set values for speed-specific descriptors.

## Test and Build Signals
Build signals include HID gadget compilation and matching prototypes. Runtime checks include configfs descriptor writes, correct `/dev/hidg*` minor creation, host enumeration with expected subclass/protocol/report descriptor, and cleanup of allocated report descriptors and minors.
