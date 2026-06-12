# Research: sources/linux/drivers/usb/misc/emi26.c

## Purpose
This file is a transient firmware loader for Emagic EMI 2|6 USB audio interfaces that enumerate without firmware. It uploads loader, FPGA bitstream, and application firmware images to the EZ-USB-based device, then intentionally declines binding so the real audio driver can claim the re-enumerated device.

## Important APIs/data structures
Important functions are `emi26_writememory()`, `emi26_set_reset()`, `emi26_load_firmware()`, and `emi26_probe()`. Firmware records are handled as `struct ihex_binrec` from requested Intel HEX firmware blobs. Constants define Anchor vendor requests, EZ-USB CPUCS reset register, internal RAM limit, and firmware paths.

## Control flow
Probe logs startup and calls `emi26_load_firmware()`, then returns `-EIO` regardless of loader success. Firmware loading allocates a 1023-byte staging buffer, requests `emi26/loader.fw`, `emi26/bitstream.fw`, and `emi26/firmware.fw`, asserts the EZ-USB CPU reset, writes the loader to internal RAM, releases reset, uploads the FPGA bitstream in grouped chunks, reloads the loader, writes external firmware records, asserts reset, writes internal firmware records, releases reset, and waits for the device to settle.

## Dependencies
The file depends on USB core, firmware loading, Intel HEX parsing, synchronous control messages, sleeps, and slab allocation. It binds to Emagic vendor ID `0x086a` and product IDs `0x0100` and `0x0102`.

## Integration points
The driver integrates with the kernel firmware search path through `MODULE_FIRMWARE()` declarations. It uses EZ-USB/Anchor vendor control requests over endpoint zero. The handoff to the actual audio stack relies on returning an error after upload so this loader does not keep the interface bound.

## Risks
Firmware upload is long and stateful; failure at any stage can leave the device partially programmed until unplug or reset. Return values from `emi26_writememory()` are treated as errors only when negative, so short writes are not distinguished. The bitstream chunking assumes record order and lengths fit the 1023-byte staging buffer. The intentional `-EIO` probe result is unusual and must not be "fixed" without changing driver handoff semantics.

## Test/build signals
Build signals include `MODULE_FIRMWARE()` entries, `MODULE_DEVICE_TABLE`, and `module_usb_driver()`. Runtime signals include successful firmware requests, reset writes to CPUCS, expected USB control traffic for internal/external/FPGA loads, device re-enumeration, and later binding by the functional EMI audio driver.
