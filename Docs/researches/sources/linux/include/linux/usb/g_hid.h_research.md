# Research: sources/linux/include/linux/usb/g_hid.h

## Purpose
This header defines the platform/function descriptor used by the USB HID gadget driver.

## Important APIs/Data Structures
`struct hidg_func_descriptor` contains HID subclass, protocol, report length, report descriptor length, and a flexible report descriptor byte array.

## Control Flow
There is no executable logic. Gadget setup code supplies this descriptor so the HID function can expose the correct report descriptor and endpoint behavior.

## Dependencies
No headers are included; the structure uses basic C integer types.

## Integration Points
HID gadget platform data or configuration code passes this descriptor to the HID gadget function.

## Risks
`report_desc_length` must match the flexible array contents, and `report_length` must match reports exchanged with the host. Incorrect subclass/protocol values affect host driver binding.

## Test/Build Signals
Signals include HID gadget builds, enumeration as keyboard/mouse/vendor HID, report descriptor parsing by hosts, and actual HID report I/O.
