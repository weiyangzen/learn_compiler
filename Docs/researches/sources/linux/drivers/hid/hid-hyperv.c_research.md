# Research: sources/linux/drivers/hid/hid-hyperv.c

## Purpose
`hid-hyperv.c` implements the Microsoft Hyper-V synthetic HID mouse/input transport. It speaks the VMBus synthetic input protocol, obtains HID descriptors from the host, creates a virtual HID device, and forwards host input reports into the HID core.

## Important APIs/data structures
Protocol structures include `synthhid_msg_hdr`, version/request/response messages, device-info/ack messages, and input reports. `struct mousevsc_dev` stores the Hyper-V device, connection/init state, protocol request/response buffers, completion, HID descriptor/report descriptor, device identity, created HID device, and report input buffer. `mousevsc_ll_driver` supplies low-level HID callbacks backed by the received report descriptor.

## Control flow
Module init registers the inner HID driver and then the VMBus driver. VMBus probe allocates `mousevsc_dev`, opens the channel, negotiates protocol version with the host, waits for initial device info, patches one known descriptor byte workaround, allocates a HID device, fills virtual bus/vendor/product/version/name fields, and adds it to HID core. Channel callbacks walk VMBus packets; protocol responses and device info complete waits, while input reports are copied into a bounded buffer and passed to `hid_input_report()` after initialization. Remove disables wakeup, closes VMBus, stops/destroys the HID device, and frees descriptors. Suspend closes the channel; resume reopens and renegotiates.

## Dependencies
The file depends on Hyper-V VMBus APIs, completions, HID low-level device APIs, HID input/hiddev connection flags, power wakeup helpers, and kernel allocation/copy helpers.

## Integration points
It registers a HID driver named `hid-hyperv` for a virtual Microsoft device ID and a VMBus driver for `HV_MOUSE_GUID`. The VMBus driver creates the HID device; the HID driver parses and starts it with `HID_CONNECT_HIDINPUT | HID_CONNECT_HIDDEV`.

## Risks
The host controls descriptor and report payloads; the code bounds some copies but still depends on protocol correctness. Device-info parsing copies the report descriptor from memory following `hid_descriptor`, so malformed lengths are dangerous if not rejected by earlier size checks. `mousevsc_hid_raw_request()` is a stub returning 0, so hidraw feature/output requests are not supported. Resume renegotiates but does not recreate the HID device, relying on refreshed descriptors/state compatibility.

## Test/build signals
Build requires Hyper-V and HID support. Runtime signals include VMBus channel open, approved protocol version 2.0, received device info/report descriptor, successful virtual HID add, and input reports reaching the input layer. Tests should cover protocol timeout, unapproved version, zero descriptor length, zero report descriptor length, oversized protocol response warning, suspend/resume, and host input before `init_complete`.
