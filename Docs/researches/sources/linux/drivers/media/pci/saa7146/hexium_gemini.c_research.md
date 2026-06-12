# Research: sources/linux/drivers/media/pci/saa7146/hexium_gemini.c

## Purpose

This file implements a V4L2/saa7146 extension driver for Hexium Gemini frame grabber cards. It initializes a KS0127B decoder over I2C, exposes nine video inputs, supports PAL/NTSC/SECAM standard setup, registers a capture video device, and attaches/detaches through the saa7146 extension framework.

## Important APIs and data structures

- `hexium_inputs[]` defines six CVBS inputs and three Y/C inputs with PAL/SECAM/NTSC standard capability.
- `struct hexium_data` is a simple register/value pair used for standard and input programming.
- `struct hexium` stores the board type, video device, I2C adapter, current input, and current standard.
- `hexium_ks0127b[]` is the KS0127B initialization register image.
- `hexium_pal[]`, `hexium_ntsc[]`, `hexium_secam[]`, and `hexium_input_select[]` contain decoder writes for standards and input muxing.
- `vv_data` and `hexium_extension` connect the board to the common saa7146 video/VBI helper layer and PCI extension registry.

## Control flow

Module load calls `hexium_init_module()`, which registers `hexium_extension`. PCI matching uses two subsystem IDs for Gemini and Gemini Dual variants. `hexium_attach()` allocates private state, enables the saa7146 I2C pins, registers an I2C adapter, configures GPIO and DD1 streaming registers, initializes the KS0127B, sets PAL and input zero, initializes saa7146-vv, installs input ioctl callbacks, and registers a V4L2 video device.

Userspace input ioctls call `vidioc_enum_input()`, `vidioc_g_input()`, and `vidioc_s_input()`. Setting an input updates `hexium->cur_input` and writes the corresponding decoder input register. Standard changes from the saa7146-vv layer call `std_callback()`, which writes PAL/NTSC/SECAM decoder register sequences and updates `cur_std`.

Detach unregisters the video device, releases saa7146-vv, removes the I2C adapter, decrements the card count, and frees private state.

## Dependencies

The driver includes `media/drv-intf/saa7146_vv.h`, Linux module/kernel APIs, the I2C SMBus API, V4L2 ioctl structures, and PCI ID matching from the saa7146 extension framework. It depends on `VIDEO_SAA7146_VV` from Kconfig.

## Integration points

- Registers as a `struct saa7146_extension` named `hexium gemini`.
- Uses `saa7146_i2c_adapter_prepare()`, `i2c_add_adapter()`, and `i2c_smbus_xfer()` for decoder programming.
- Uses `saa7146_vv_init()` and `saa7146_register_device()` to expose the V4L2 video node.
- Hooks input callbacks into `vv_data.vid_ops`; standard handling is through `vv_data.std_callback`.

## Risks

- The comment notes Gemini Dual is not fully supported; `h_offset` may differ for Dual hardware.
- Decoder initialization writes a full 256-byte register image and logs failures but continues, which may leave partially initialized hardware.
- `hexium_set_input()` and `hexium_set_standard()` return `-1` on I2C failure, but ioctl paths mostly do not propagate that detail.
- The driver mutates global `vv_data.vid_ops` at attach time, which assumes compatible single-driver usage.

## Test/build signals

Build signals include successful compilation with `CONFIG_VIDEO_HEXIUM_GEMINI` and `VIDEO_SAA7146_VV`. Runtime signals include extension registration, PCI subsystem ID match, I2C adapter registration named `hexium gemini`, successful KS0127B writes at address `0x6c`, V4L2 video device registration, input enumeration for nine inputs, and standard switching without I2C errors.
