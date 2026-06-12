# Research: sources/linux/drivers/hid/hid-picolcd_lcd.c

## Purpose

This file registers a Linux LCD class device for PicoLCD contrast control. It maps class-device contrast operations to the PicoLCD `REPORT_CONTRAST` HID output report.

## Important APIs and Data Structures

The LCD callbacks are `picolcd_get_contrast()` and `picolcd_set_contrast()` in `struct lcd_ops`. Public functions are `picolcd_init_lcd()`, `picolcd_exit_lcd()`, and `picolcd_resume_lcd()`. Runtime state lives in `struct picolcd_data` fields `lcd` and `lcd_contrast`.

## Control Flow

Initialization validates that the contrast report has one 8-bit value, registers an LCD device named after the HID device, sets maximum contrast to `0xff`, initializes the cached contrast to `0xe5`, stores the LCD pointer, and sends the default contrast. Set operations mask the requested contrast to 8 bits, store it, write the HID field under `data->lock`, and submit the report unless the device is failed. Resume simply resends the cached contrast when the LCD device exists.

## Dependencies

The file depends on HID core, fb headers for class integration context, the LCD subsystem, and the shared PicoLCD header. It uses `picolcd_out_report()` and common device lock/status fields.

## Integration Points

`hid-picolcd_core.c` calls `picolcd_init_lcd()` during LCD-mode probe and `picolcd_resume_lcd()` on reset/resume paths. `hid-picolcd_fb.c` can attach the LCD device to the framebuffer when both options are enabled.

## Risks

The exit path assumes a valid LCD pointer when called after successful init. Contrast is truncated to 8 bits. Any changes to report validation must remain aligned with the hardware report descriptor or contrast writes will fail at probe.

## Test and Build Signals

Build requires `CONFIG_HID_PICOLCD_LCD` and LCD class support. Runtime validation includes LCD class device creation, contrast sysfs writes producing HID contrast reports, and reset/resume restoring the cached contrast.
