# Research: sources/linux/drivers/media/usb/stk1160/stk1160-core.c

## Purpose
Core USB and device-lifetime implementation for the STK1160 capture driver. It binds USB IDs, exposes register read/write helpers, discovers endpoints and packet sizes, registers the V4L2 device, creates the I2C adapter and SAA711x decoder, configures AC97/video state, and tears everything down on disconnect.

## Important APIs/Data Structures
- `stk1160_id_table` binds vendor/product `05e1:0408`.
- `stk1160_read_reg` and `stk1160_write_reg` wrap USB control transfers for chip registers.
- `stk1160_select_input`, `stk1160_reg_reset`, `stk1160_scan_usb`, `stk1160_probe`, `stk1160_disconnect`, and `stk1160_release` drive hardware and object lifetime.
- `saa7113_addrs` supplies I2C probe addresses for the video decoder subdevice.

## Control Flow
Probe allocates `struct stk1160`, registers the V4L2 device, scans USB alternate settings/endpoints for video and audio characteristics, initializes locks/queues, resets registers, registers I2C, attaches the decoder subdevice, performs AC97 setup, configures vb2/video registration, and stores interface data. Disconnect clears interface data, unregisters the video device, stops isochronous capture, unregisters I2C, and releases the V4L2 device when references drain.

## Dependencies
Depends on Linux USB, V4L2 core, SAA711x media subdevice definitions, memory allocation, and local `stk1160.h`/`stk1160-reg.h`.

## Integration Points
Provides register helpers and input selection used by V4L2, I2C, AC97, and video paths. Registers the module through `stk1160_usb_driver` and coordinates the local multi-object driver linked by the Makefile.

## Risks
Endpoint/alternate-setting discovery is hardware-sensitive; wrong max packet selection can break streaming. Disconnect must coordinate with active vb2 queues and URBs. Register resets and input selection affect the external decoder, so ordering with I2C subdevice initialization matters.

## Test/Build Signals
Runtime probe logs should show USB endpoint detection, V4L2 device registration, SAA711x subdevice availability, and a video node. Stress signals include repeated plug/unplug and changing inputs while streaming without control-transfer or URB errors.
