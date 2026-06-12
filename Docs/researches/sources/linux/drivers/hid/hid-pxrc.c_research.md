# Research: sources/linux/drivers/hid/hid-pxrc.c

## Purpose

This driver supports the PhoenixRC 8-axis flight controller. It replaces the device's broken report descriptor with a fixed joystick descriptor and reconstructs separate slider and dial axes from alternating raw reports.

## Important APIs and Data Structures

`struct pxrc_priv` stores the last slider value, last dial value, and an `alternate` flag. `pxrc_rdesc_fixed` is the replacement HID report descriptor defining eight 8-bit joystick axes: X, Slider, Y, Z, Rx, Ry, Rz, and Dial. The driver implements `.report_fixup`, `.raw_event`, and `.probe`.

## Control Flow

Probe allocates private state, stores it with `hid_set_drvdata()`, parses the descriptor, and starts HID normally. During parsing, `pxrc_report_fixup()` always returns the fixed descriptor and updates the descriptor size. For each raw input report, `pxrc_raw_event()` alternately treats byte 7 as slider or dial, stores it, writes the cached slider into `data[1]` and cached dial into `data[7]`, toggles the alternate flag, and lets generic HID continue processing.

## Dependencies

The file depends on HID core, device/module infrastructure, and PhoenixRC ids from `hid-ids.h`. It uses devm allocation for private state.

## Integration Points

The driver binds the PhoenixRC USB id under `USB_VENDOR_ID_MULTIPLE_1781`. Generic HID input handles the corrected joystick axes after descriptor replacement and raw report normalization.

## Risks

The descriptor is unconditionally replaced for matched devices, so any hardware variant with a different packet format would be forced into this layout. Alternating byte 7 between slider and dial assumes reports arrive in strict order; dropped reports can temporarily swap or stale one axis until the sequence realigns.

## Test and Build Signals

Runtime validation includes the descriptor fixup log, joystick axes visible with eight absolute controls, and independent slider/dial movement despite the hardware's alternating report behavior.
