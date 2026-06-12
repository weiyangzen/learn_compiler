# Research: sources/linux/drivers/usb/misc/emi62.c

## Purpose
This file is a transient firmware loader for Emagic EMI 6|2m USB audio interfaces that enumerate without firmware. It loads EZ-USB loader firmware, FPGA bitstream, and either SPDIF or MIDI application firmware, then releases the interface for the real audio driver.

## Important APIs/data structures
Important functions are `emi62_writememory()`, `emi62_set_reset()`, `emi62_load_firmware()`, and `emi62_probe()`. Firmware is parsed as `struct ihex_binrec`. `FIRMWARE_FW` selects `emi62/spdif.fw` when `SPDIF` is defined, otherwise `emi62/midi.fw`.

## Control flow
Probe invokes the loader and returns `-EIO` to avoid binding permanently. The loader requests `emi62/loader.fw`, `emi62/bitstream.fw`, and the selected final firmware. It asserts CPU reset, writes the loader to internal RAM, releases reset, streams the FPGA bitstream in up to 1023-byte chunks, reloads the loader, releases reset, writes external firmware records, asserts reset, writes internal firmware records using the external-load request in this implementation, releases reset, and waits for the device to settle.

## Dependencies
The file depends on USB core, firmware loading, Intel HEX parsing, delays, slab allocation, and synchronous vendor control messages. It matches Emagic vendor ID `0x086a` and product ID `0x0110`.

## Integration points
The module advertises firmware file dependencies with `MODULE_FIRMWARE()`. It talks to the device through Anchor-style EZ-USB control requests and relies on the USB/audio stack to handle the device after firmware upload and re-enumeration.

## Risks
The firmware flavor is compile-time selected, so SPDIF versus MIDI behavior depends on the source macro rather than runtime configuration. The upload sequence has many hardware-dependent timing assumptions. Short control writes are not differentiated from full writes unless negative. Like `emi26.c`, the deliberate probe failure is a handoff mechanism and should be preserved unless the broader binding model changes.

## Test/build signals
Build signals include the USB ID table, firmware declarations, and `module_usb_driver()`. Runtime signals include successful firmware lookup for the selected flavor, reset transitions, FPGA and firmware control writes, device re-enumeration, and subsequent binding by the functional audio driver.
