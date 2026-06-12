# Research: sources/linux/drivers/video/backlight/ipaq_micro_bl.c

## Purpose
`ipaq_micro_bl.c` controls the iPAQ Atmel microcontroller backlight. It exposes the microcontroller brightness command as a raw backlight with 256 levels.

## Important APIs/Data Structures
The driver uses `micro_bl_ops` with only `update_status`. Static `micro_bl_props` define raw type and max brightness 255. The backlight private data is the parent `struct ipaq_micro`, retrieved from the platform parent.

## Control Flow
Probe retrieves the parent microcontroller state, registers a backlight named `ipaq-micro-backlight`, sets a default brightness of 64, stores the backlight in platform data, and sends the initial command. Updates build an `ipaq_micro_msg` with command `MSG_BACKLIGHT`, payload length 3, an enable byte based on nonzero brightness, and the brightness byte, then submit it with `ipaq_micro_tx_msg_sync()`.

## Dependencies
It depends on the iPAQ micro MFD interface, platform devices, and the backlight core.

## Integration Points
The parent microcontroller platform creates the child named `ipaq-micro-backlight`. Userspace brightness writes become synchronous microcontroller messages.

## Risks
There is no `get_brightness` callback, so readback is managed by the backlight core properties rather than hardware. Synchronous message failure directly fails update. Payload semantics are microcontroller-firmware-specific.

## Test/Build Signals
Build requires the iPAQ micro headers. Runtime signals include successful platform child probe, backlight registration, and successful microcontroller transactions on brightness changes.
