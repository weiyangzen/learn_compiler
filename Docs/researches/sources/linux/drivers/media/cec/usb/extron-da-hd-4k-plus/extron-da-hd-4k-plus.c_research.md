# Research: sources/linux/drivers/media/cec/usb/extron-da-hd-4k-plus/extron-da-hd-4k-plus.c

## Purpose
This file implements the Extron DA HD 4K Plus HDMI splitter CEC driver. It speaks the device serial protocol over serio, manages multiple CEC adapters and V4L2 video nodes, reads/writes EDID, tracks HPD/signal state, and delegates CEC splitter policy to `cec-splitter.c`.

## Important APIs/Data Structures
The driver state is defined in `extron-da-hd-4k-plus.h`: `struct extron` for the unit and `struct extron_port` for each input/output port. Key functions include serial send/wait helpers, EDID parsing/updating/writing, IRQ work parsing, CEC adapter callbacks, V4L2 ioctl handlers for inputs/outputs/EDID, setup and setup-thread routines, and serio connect/disconnect.

## Control Flow
Connect allocates the device, opens serio, starts setup, and registers adapters/devices after querying unit information and ports. Serial interrupts collect response frames into buffers and schedule work. Command helpers serialize writes through the serio lock and use completions for replies. Per-port events update signal, EDID, physical address, and TX completion state. CEC callbacks transmit serial commands and route received messages through splitter helpers. V4L2 ioctls expose routing and EDID operations.

## Dependencies
It depends on serio, workqueues, kthreads, completions, mutexes/spinlocks, the CEC framework, V4L2 core/device/ioctl APIs, HDMI EDID helpers, and the local splitter/header files.

## Integration Points
It is selected by the Extron USB CEC Kconfig entry, built from the local Makefile, registers a serio driver, creates per-port CEC adapters, and registers V4L2 video devices for the splitter interface. Module parameters control debug, vendor ID, manufacturer name, and HPD behavior.

## Risks
This is a large asynchronous driver: command completions, serial frame parsing, delayed EDID work, setup thread lifetime, port disconnect flags, and CEC/V4L2 registration ordering all interact. EDID parsing and writes must preserve checksums and block limits. Per-port queues are bounded and can drop messages if work processing lags.

## Test/Build Signals
Build requires CEC, serio, V4L2, media controller, and HDMI support. Runtime signals include successful unit query, port enumeration, adapter/video-device registration, stable serial command replies, readable/writable EDID through V4L2, and correct CEC fanout/TX completion reporting.
