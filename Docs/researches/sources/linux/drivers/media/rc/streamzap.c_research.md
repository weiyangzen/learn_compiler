# Research: sources/linux/drivers/media/rc/streamzap.c

## Purpose
This USB driver supports Streamzap PC Remote infrared receivers. It decodes the device's compact nibble/byte timing stream into rc-core raw IR pulse/space events and registers a raw receiver using the Streamzap keymap.

## Important APIs/data structures
`enum StreamzapDecoderState` tracks whether incoming bytes represent combined pulse/space nibbles, full pulse bytes, full space bytes, or a pulse to ignore after a full pulse. `struct streamzap_ir` stores the rc device, USB URB, coherent input buffer, DMA address, buffer length, decoder state, and physical path.

Key functions are `sz_push*` helpers, `sz_process_ir_data`, `streamzap_callback`, `streamzap_init_rc_dev`, probe/disconnect, and suspend/resume.

## Control flow
Probe validates that the interface has one interrupt IN endpoint with a nonzero packet size, allocates device state, a coherent input buffer, and an URB, registers an `RC_DRIVER_IR_RAW` device, fills the interrupt URB, stores interface data, and submits the URB.

URB completion decodes bytes with a small state machine. Nibbles encode half pulse and half space durations, special high/low nibbles indicate that the next byte carries a full duration, and `SZ_TIMEOUT` maps to a timeout-sized space. Each decoded event is stored with filtering, then raw decoding is woken.

## Dependencies
The driver depends on USB interrupt URBs, coherent DMA buffer allocation, rc-core raw events, USB input ID helpers, and the `RC_MAP_STREAMZAP` keymap.

## Integration points
It integrates with rc-core through `rc_allocate_device`, `rc_register_device`, raw event storage, and a fixed receive resolution of 256 us. It integrates with USB core through the Streamzap vendor/product ID table and suspend/resume URB management.

## Risks
The visible source contains a suspicious extra closing brace in `streamzap_init_rc_dev`, which is a compile-risk signal in this repository snapshot. Error cleanup after failed URB submit calls `rc_free_device` without an obvious preceding `rc_unregister_device`, even though registration succeeded in `streamzap_init_rc_dev`; this should be reviewed against rc-core lifetime rules. Timing resolution is coarse and device-specific.

## Test/build signals
`MODULE_DEVICE_TABLE(usb, ...)` and `module_usb_driver` provide build and autoload signals. Tests should cover probe endpoint validation, state-machine decoding of all special byte forms, timeout byte handling, URB resubmission, suspend/resume, disconnect cleanup, and compilation of the apparent brace structure.
