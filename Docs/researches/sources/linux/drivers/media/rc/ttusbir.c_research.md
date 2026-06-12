# Research: sources/linux/drivers/media/rc/ttusbir.c

## Purpose
This USB driver supports TechnoTrend USB IR receivers. It consumes continuous isochronous sample streams, converts one-bit-per-sample data into raw pulse/space durations, registers an rc-core raw receiver, and exposes a power LED.

## Important APIs/data structures
`struct ttusbir` owns the rc device, USB device, four isochronous URBs, LED class device, bulk URB and buffer for LED control, endpoint indexes, LED state, completion guard, and physical path. Timing constants define `US_PER_BYTE` and `US_PER_BIT`; each 128-byte URB payload is decoded into raw IR.

Key functions include LED brightness handlers, `ttusbir_set_led`, bulk completion, `ttusbir_process_ir_data`, isochronous completion, probe/disconnect, and suspend/resume.

## Control flow
Probe searches interface alternate settings for an isochronous IN endpoint with 0x10 max packet size and a bulk OUT endpoint with 0x20 max packet size. It selects that altsetting, allocates four eight-packet isochronous URBs with coherent 128-byte buffers, allocates a bulk LED URB, registers LED feedback, configures and registers an `RC_DRIVER_IR_RAW` device, stores interface data, and submits all isochronous URBs.

Each isochronous completion decodes bytes. All-ones means silence, zero means pulse, and mixed bytes are split at one edge to produce two events. It wakes raw decoding only when at least one event was accepted by filtering.

## Dependencies
The driver depends on USB isochronous and bulk URBs, coherent DMA allocation, LED class support, rc-core raw events, USB input ID helpers, and `RC_MAP_TT_1500`.

## Integration points
It integrates with rc-core through raw event storage and device timeout fields. LED feedback integrates with the `rc-feedback` trigger. USB PM paths kill/resubmit isochronous URBs and suspend/resume the LED.

## Risks
The visible source contains a suspicious extra closing brace inside the URB allocation loop, which is a compile-risk signal in this repository snapshot. The device continuously generates traffic even when idle, so filtering and avoiding unnecessary wakeups are important. LED state uses atomics and memory barriers to serialize bulk URB reuse, which is easy to regress.

## Test/build signals
USB ID `0x0b48:0x2003` and `module_usb_driver` provide autoload/build signals. Tests should cover alternate-setting discovery, isochronous decode cases, continuous idle load, LED submit coalescing, partial probe unwind, suspend/resume URB resubmission, and compilation around the observed brace structure.
