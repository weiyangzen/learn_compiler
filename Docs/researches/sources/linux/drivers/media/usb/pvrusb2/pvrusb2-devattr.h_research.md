# Research: sources/linux/drivers/media/usb/pvrusb2/pvrusb2-devattr.h

## Purpose
Defines the PVRUSB2 device-description schema and constants used to describe supported hardware variants.

## Important APIs/Data Structures
- Client IDs identify chip-level modules such as MSP3400, CX25840, SAA7115, tuner, CS53L32A, WM8775, and demod.
- Routing, digital, LED, and IR scheme constants classify hardware behavior.
- `struct pvr2_device_client_desc`, `pvr2_device_client_table`, and `pvr2_string_table` describe client modules and firmware lists.
- `struct pvr2_device_desc` stores the full capability/policy descriptor for one hardware family.
- Declares `extern struct usb_device_id pvr2_device_table[]`.

## Control Flow
No executable logic. The main driver reads descriptor fields selected from the USB ID table to guide initialization and runtime behavior.

## Dependencies
Includes USB modalias data, videodev2, and optionally `pvrusb2-dvb.h` when DVB support is enabled.

## Integration Points
Consumed by device-attribute definitions, hardware initialization, routing adapters, DVB creation, firmware handling, and input capability logic.

## Risks
Bitfield packing and descriptor semantics are shared across many files; adding a flag or scheme requires coordinated updates. Conditional `dvb_props` presence changes struct layout depending on config, so all users must compile under matching configuration.

## Test/Build Signals
Compiler checks across DVB and non-DVB configs validate descriptor layout. Runtime tests should confirm each descriptor's capabilities match actual device behavior.
