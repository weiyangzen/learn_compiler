# Research: sources/linux/sound/soc/sdca/sdca_hid.c

## Purpose
This file bridges SDCA HIDE entities to the Linux HID subsystem. It creates a SoundWire HID device from firmware-provided HID/report descriptors and processes SDCA HID input reports delivered through UMP buffers.

## Important APIs/Data Structures
The exported APIs are `sdca_add_hid_device()` and `sdca_hid_process_report()`. The file defines a minimal `hid_ll_driver` named `sdw_hid_driver` with parse/start/stop/open/close/raw_request callbacks. HID descriptors and report descriptors are stored in `entity->hide`.

## Control Flow
`sdca_add_hid_device()` allocates a HID device, fills low-level driver, parent, bus type `BUS_SDW`, HID version, generated name/phys strings, and `driver_data = entity`, then calls `hid_add_device()`. If the only failure is `-ENODEV`, it still leaves normal HID matching behavior to the subsystem.

When a HIDTX current-owner interrupt fires, `sdca_hid_process_report()` verifies host UMP ownership, reads the report bytes with `sdca_ump_read_message()`, returns ownership to the device, and submits the input report with `hid_input_report()`.

## Dependencies
The file depends on HID core, SoundWire identifiers, SDCA parser-populated HIDE metadata, SDCA interrupt state, and UMP helpers. Raw HID GET_REPORT/SET_REPORT requests are placeholders and do not yet perform device transfers.

## Integration Points
`sdca_functions.c` calls `sdca_add_hid_device()` while parsing a HIDE entity with valid HID/report descriptors. `sdca_interrupts.c` routes HIDE HIDTX current-owner IRQs to `sdca_hid_process_report()`. The resulting HID device can bind to standard HID/input drivers.

## Risks
Only input reports delivered by interrupt/UMP are implemented; raw feature/output reports are not. Report descriptor size is bounded by `HID_MAX_DESCRIPTOR_SIZE`, and malformed firmware descriptors will fail HID parse. The code assumes the HIDE entity's HID pointer exists before an interrupt is processed.

## Test/Build Signals
Build with `CONFIG_SND_SOC_SDCA_HID` and HID support. Runtime signals include successful HID device creation with a `HID sdw:...` name, successful report descriptor parsing, and input events produced after SDCA HIDTX interrupts.
