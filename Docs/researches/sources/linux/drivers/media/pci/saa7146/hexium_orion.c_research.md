# Research: sources/linux/drivers/media/pci/saa7146/hexium_orion.c

## Purpose

This file implements the V4L2/saa7146 extension driver for Hexium HV-PCI6 and Orion frame grabber cards. It detects older and newer Orion variants, initializes a Philips SAA7110 decoder over I2C, exposes nine analog video inputs, registers a capture device, and routes input selection through decoder register sequences.

## Important APIs and data structures

- `hexium_inputs[]` describes six CVBS and three Y/C inputs.
- `struct hexium_data` stores decoder register/value pairs.
- `struct hexium` stores the board type, video device, I2C adapter, and current input.
- `hexium_saa7110[]` is the SAA7110 default register image.
- `hexium_input_select[]` holds eight decoder writes per input for CVBS/Y/C routing.
- `hexium_standards[]` provides PAL, NTSC, and SECAM capture geometry to the saa7146-vv layer.
- `pci_tbl`, `extension`, and `vv_data` register the board with PCI and the common saa7146 helper layer.

## Control flow

Module initialization registers the saa7146 extension. Unlike Gemini, Orion has a `probe` callback. `hexium_probe()` rejects revision-zero saa7146 devices, allocates state, enables I2C pins and DD1 registers, registers an I2C adapter, sets control GPIOs, then identifies the card either from subsystem IDs or by probing for an SAA7110 at I2C address `0x4e`. On success it stores private state in `dev->ext_priv`.

`hexium_attach()` initializes saa7146-vv, installs input ioctl callbacks, registers the V4L2 video device, initializes the SAA7110 register set, and selects input zero. Input ioctls enumerate, get, and set `cur_input`; setting input writes the eight-entry sequence from `hexium_input_select[]`. Standard callback currently returns success without additional hardware programming.

Detach unregisters the V4L2 device, releases saa7146-vv, deletes the I2C adapter, decrements the card count, and frees state.

## Dependencies

The file depends on `media/drv-intf/saa7146_vv.h`, Linux module/kernel APIs, I2C SMBus operations, PCI matching, and V4L2 structures. It requires the common saa7146-vv support selected by Kconfig.

## Integration points

- Provides `probe`, `attach`, and `detach` callbacks in `struct saa7146_extension`.
- Uses PCI subsystem IDs for newer cards and I2C probing for older cards without EEPROM.
- Uses the common saa7146-vv layer for video device registration and standard geometry handling.
- Programs saa7146 GPIO and DD1 registers directly for board-specific decoder control.

## Risks

- The generic PCI ID entry with zero subsystem IDs makes careful probe rejection important to avoid claiming unrelated saa7146 boards.
- `hexium_attach()` returns `-1` on video registration failure without releasing `saa7146_vv`, which is a cleanup risk.
- Standard selection is not actively programmed in `std_callback()`, so standard behavior depends on the decoder defaults and saa7146-vv geometry.
- I2C programming errors in input selection return `-1`, but callers do not always convert that into detailed V4L2 errors.

## Test/build signals

Build signals include successful compilation with `CONFIG_VIDEO_HEXIUM_ORION`. Runtime signals include extension registration, successful probe by subsystem ID or SAA7110 read, I2C adapter named `hexium orion`, V4L2 device registration, SAA7110 initialization writes, valid enumeration of nine inputs, and stable input switching across CVBS/Y/C modes.
