# Research: sources/linux/drivers/media/radio/si470x/radio-si470x-usb.c

## Purpose
This file implements the USB HID transport driver for Si470x FM radio receivers, sharing V4L2/tuning logic with the Si470x common implementation.

## Important APIs/Data Structures
- USB HID report helpers `si470x_get_report()` and `si470x_set_report()` handle register, entire-register, LED, scratch, and bootloader report formats.
- `si470x_get_register()`, `si470x_set_register()`, and `si470x_get_all_registers()` adapt HID reports to the common register cache.
- `si470x_int_in_callback()` processes interrupt endpoint status/RDS reports and fills the common RDS buffer.
- Probe allocates USB buffers, interrupt URB, V4L2/control state, RDS buffer, and the common video template.

## Control Flow
Probe validates the USB device and interrupt endpoint, distinguishes real Si470x hardware from Raremono on shared IDs, registers V4L2 state, checks chip/scratch versions, sets LED connect state, starts the interrupt URB and radio, tunes a default frequency, and registers the radio node. The interrupt callback updates `STATUSRSSI`, completes seek/tune waits, copies RDS registers from reports, filters unsynchronized RDS, formats four 3-byte blocks, wakes readers, and resubmits the URB. Suspend kills the URB and stops the radio; resume restarts both.

## Dependencies
It depends on USB core, HID report requests, unaligned endian helpers through the shared header, V4L2 common exports, completions, wait queues, and the common Si470x register definitions.

## Integration Points
The driver registers multiple USB HID IDs and exports a V4L2 radio node backed by the common Si470x ioctl/control logic. It coordinates with `radio-raremono.c` by rejecting `10c4:818a` devices whose Si470x device ID check fails.

## Risks
URB teardown and disconnect must race safely with read/poll and resubmission. The shared `usb_buf` is used by control paths, so access must remain serialized by V4L2 locking. RDS data is only accepted when the device reports synchronization. The snapshot includes a duplicated TODO comment, harmless but source review should catch nearby concurrency TODOs.

## Test/Build Signals
Build should include USB transport plus common symbols and module aliases for all listed USB IDs. Runtime tests should cover probe on supported IDs, Raremono rejection, interrupt URB start/resubmit/kill, RDS read/poll, LED state set, firmware/hardware version warnings, suspend/resume, and disconnect with open file handles.
