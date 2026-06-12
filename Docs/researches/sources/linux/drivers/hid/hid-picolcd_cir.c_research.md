# Research: sources/linux/drivers/hid/hid-picolcd_cir.c

## Purpose

This file exposes the PicoLCD infrared receiver as a Linux rc-core raw IR device. It converts the PicoLCD IR HID report format into `ir_raw_event` pulse/space durations.

## Important APIs and Data Structures

`picolcd_raw_cir()` is the raw report consumer called by the core when `REPORT_IR_DATA` arrives. `picolcd_init_cir()` allocates and registers an `rc_dev`, and `picolcd_exit_cir()` unregisters it. Open and close callbacks clear or set the shared `PICOLCD_CIR_SHUN` status bit to control whether incoming IR reports are consumed.

## Control Flow

On initialization, the file creates an `RC_DRIVER_IR_RAW` device, allows all decodable IR protocols, sets default map `RC_MAP_RC6_MCE`, assigns identity fields from the HID device, and registers with rc-core.

For each IR report, `picolcd_raw_cir()` first checks under `data->lock` that an rc device exists and is not shunned. It then interprets the first byte as a payload length, walks 16-bit big-endian intervals, treats the high bit as a pulse indicator, converts negated pulse values back to durations, applies a first-interval quirk for long non-first reports, stores each raw event, and calls `ir_raw_event_handle()`.

## Dependencies

The file depends on HID core, rc-core, input/media headers, and the shared PicoLCD header. It uses `PICOLCD_CIR_SHUN` and `data->lock` from `struct picolcd_data`.

## Integration Points

`hid-picolcd_core.c` calls `picolcd_init_cir()` during LCD-mode probe and dispatches `REPORT_IR_DATA` to `picolcd_raw_cir()` from the raw-event handler. User space receives decoded remote-control events through rc-core/LIRC infrastructure.

## Risks

The report parser trusts the declared length after bounding it to the received size. The pulse/space sign convention is noted as possibly hardware-dependent, so changes may affect remote compatibility. Close/open state is only a shun bit; incoming reports are still acknowledged by the HID raw path.

## Test and Build Signals

Build requires `CONFIG_HID_PICOLCD_CIR` and rc-core. Runtime signals are successful rc device registration, IR raw events appearing when the device is open, no event delivery when closed/shunned, and reliable decoding of known remotes such as the default RC6 MCE map.
