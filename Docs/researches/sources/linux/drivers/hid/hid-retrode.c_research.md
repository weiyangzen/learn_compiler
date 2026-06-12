# Research: sources/linux/drivers/hid/hid-retrode.c

## Purpose
This driver improves Retrode 2 controller adapter input presentation. It enables multi-input splitting and gives each generated input device a descriptive name based on report ID.

## Important APIs/Data Structures
`CONTROLLER_NAME_BASE` is the common device-name prefix. `retrode_input_configured()` reads `hi->report->field[0]->report->id` and assigns a managed string to `hi->input->name`. `retrode_devices[]` matches the Future Technology Retrode 2 USB ID.

## Control Flow
`retrode_probe()` sets `HID_QUIRK_MULTI_INPUT`, parses the HID descriptor, and starts HID hardware. For each configured input device, `retrode_input_configured()` maps report ID 0 to "SNES Mouse", IDs 1 and 2 to numbered "SNES / N64" devices, IDs 3 and 4 to numbered "Mega Drive" devices, and unknown IDs to an error plus "Unknown". It allocates the final name with `devm_kasprintf()`.

## Dependencies
The file depends on HID parse/start, HID input configuration hooks, input device structures, managed allocation, and the device IDs in `hid-ids.h`.

## Integration Points
The HID driver's `.input_configured` hook runs after generic HID has created input devices. The multi-input quirk affects HID core parsing so multiple controller reports become separate input devices.

## Risks
The code assumes the first report field exists for each input. New Retrode firmware with different report IDs would still work functionally but produce "Unknown" names and a log error.

## Test/Build Signals
Build verifies HID input hook signatures. Runtime testing should attach a Retrode 2 with supported extensions and confirm separate input devices have the expected names.
