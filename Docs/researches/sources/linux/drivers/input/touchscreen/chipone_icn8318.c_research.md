# Research: sources/linux/drivers/input/touchscreen/chipone_icn8318.c

## Purpose
`chipone_icn8318.c` drives ChipOne ICN8318 I2C touchscreen controllers. It reads packed multitouch frames, reports up to five direct contacts, controls a wake GPIO, and puts the chip into hibernate when closed or suspended.

## Important APIs/Data Structures
`struct icn8318_touch` describes one packed contact with slot, big-endian X/Y, pressure/width, and event code. `struct icn8318_touch_data` contains a softbutton byte, touch count, and five contacts. `struct icn8318_data` stores the I2C client, input device, wake GPIO, and touchscreen transform properties.

The driver uses raw `i2c_transfer()` to write the touch-data register then read the frame, input MT slot helpers, `touchscreen_report_pos()`, GPIO descriptors, threaded IRQs, and PM helpers.

## Control Flow
Probe requires an IRQ, allocates state/input, gets a mandatory `wake` GPIO initially low, configures MT X/Y axes, parses touchscreen properties and requires nonzero X/Y maxima, initializes five MT slots, requests the threaded IRQ, immediately stops the device until input open, registers input, and stores client data. Open enables IRQ and asserts wake. Close disables IRQ, writes hibernate to the power register, and deasserts wake.

The IRQ reads a full touch frame, ignores softbutton frames, clamps excessive touch counts, iterates contacts, maps each contact's hardware slot, marks slots active for update events and inactive for end/no-data events, reports transformed positions for active contacts, syncs the MT frame, and syncs input. Suspend/resume lock the input mutex and stop/start only if the input device is enabled.

## Dependencies
The file depends on I2C, input MT, GPIO descriptors, IRQ, OF, PM, and common touchscreen property parsing. It requires firmware-provided touchscreen size properties and a `wake` GPIO.

## Integration Points
The OF compatible is `"chipone,icn8318"`. The I2C ID table is present only for I2C subsystem requirements. The driver name is `"chipone_icn8318"` and the input name is `client->name`.

## Risks
`icn8318_read_touch_data()` returns the raw `i2c_transfer()` count, so positive short/partial transfer handling is not as strict as some other drivers. Softbutton data is intentionally ignored because key bindings are not defined. Missing touchscreen-size properties cause probe failure. Open/close and PM both manipulate IRQ and power state, so the input mutex use must be preserved.

## Test/Build Signals
Build with I2C, GPIO, input MT, OF, and PM. Runtime tests should verify wake GPIO polarity, hibernate writes on close/suspend, frame reads, event-code interpretation for update/end, slot cleanup through `INPUT_MT_DROP_UNUSED`, size property validation, and resume behavior when input is open.
