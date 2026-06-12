# Research: sources/linux/drivers/input/misc/powermate.c

## Purpose
USB input driver for Griffin PowerMate/SoundKnob and Contour Jog dial devices. It reports dial rotation and button state, and accepts `MSC_PULSELED` input events to program the device LED.

## Important APIs/Data Structures
`struct powermate_device` owns USB interrupt/control URBs, coherent input data, a USB control request, LED state fields, a spinlock, and the input device. Input capabilities are `BTN_0`, `REL_DIAL`, and `MSC_PULSELED`. USB APIs include `usb_fill_int_urb()`, `usb_submit_urb()`, `usb_fill_control_urb()`, coherent buffers, and `module_usb_driver()`.

## Control Flow
Probe validates the interrupt-in endpoint, allocates the device/input/URBs/buffers, submits the interrupt URB, registers input, and queues default LED state. `powermate_irq()` decodes byte 0 as button and byte 1 as relative dial movement, reports events, and resubmits the URB. `powermate_input_event()` decodes a packed LED command and calls `powermate_pulse_led()`, which marks pending updates. `powermate_sync_state()` serializes one vendor control request at a time; completion immediately sends the next pending update.

## Dependencies
Depends on USB core, USB input helpers, an interrupt endpoint with 3-6 byte payloads, and vendor-specific control request semantics.

## Integration Points
The input layer exposes normal events to userspace and uses the input event callback as the LED control ingress. USB driver matching covers old/new PowerMate product IDs and Contour Jog.

## Risks
LED state synchronization is asynchronous and protected by a spinlock; missed `requires_update` bits can desynchronize hardware. Probe submits the IRQ URB before input registration, so failure paths must kill it. Unknown payload sizes are tolerated by clamping, which may hide descriptor quirks.

## Test/Build Signals
Build requires USB and input support. Runtime signals are device binding by USB ID, dial/button events in evdev, accepted `MSC_PULSELED` writes, and clean disconnect with both URBs killed.
