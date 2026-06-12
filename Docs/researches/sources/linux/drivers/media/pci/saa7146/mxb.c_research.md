# Research: sources/linux/drivers/media/pci/saa7146/mxb.c

## Purpose

This file implements the V4L2/saa7146 driver for the Siemens-Nixdorf Multimedia eXtension Board. It wires together saa7146 capture, SAA7111A video decoding, tuner control, TDA9840 audio mode control, TEA6415C video routing, dual TEA6420 audio routing, optional VBI capture, and optional SAA7740 sound module initialization.

## Important APIs and data structures

- `mxb_inputs[]` defines tuner, AUX1, AUX3 composite, and AUX3 S-Video inputs.
- `mxb_audios[]`, `TEA6420_cd[][]`, and `TEA6420_line[][]` describe six audio sources and audio matrix routing to CD and line outputs.
- `struct mxb` stores video/VBI devices, I2C adapter, V4L2 subdevice pointers, current input/audio/mute state, audio mode, and tuner frequency.
- Subdevice call macros (`saa7111a_call`, `tda9840_call`, `tea6415c_call`, `tuner_call`, `call_all`) centralize V4L2 subdevice dispatch.
- `mxb_saa7740_init[]` contains reverse-engineered initialization data for an optional sound arena module.
- `vv_data`, `standard[]`, and `extension` connect the board to saa7146-vv and PCI extension registration.

## Control flow

Module load registers the MXB saa7146 extension. `mxb_attach()` initializes the saa7146-vv layer, calls `mxb_probe()`, installs video and VBI ioctl callbacks, registers the video device, optionally registers the VBI device for nonzero saa7146 revisions, increments the board count, and calls `mxb_init_done()`.

`mxb_probe()` creates the audio mute control, allocates `struct mxb`, registers the I2C adapter, instantiates all required I2C subdevices, verifies they exist, stores private state, and applies initial controls. `mxb_init_done()` mutes audio, sets the default PAL-BG video standard, configures tuner type/frequency, routes video and audio defaults, initializes audio mode, probes/initializes the optional SAA7740, and programs saa7146 HPS/DD1 registers.

Userspace input changes call `vidioc_s_input()`, which updates HPS source/sync, switches TEA6415C routing for tuner/AUX1 or selects direct SAA7111A composite/S-Video inputs, updates allowed standards on video/VBI devices, and routes audio unless muted. Tuner, frequency, audio enumeration, audio get/set, and standard callbacks forward to the appropriate subdevices and maintain cached state.

Detach mutes audio, unregisters video and optional VBI devices, releases saa7146-vv, deletes the I2C adapter, and frees private state.

## Dependencies

The file depends on `media/drv-intf/saa7146_vv.h`, tuner and V4L2 common APIs, `media/i2c/saa7115.h`, local `tea6415c.h` and `tea6420.h`, Linux module/kernel APIs, I2C APIs, and optional `CONFIG_VIDEO_ADV_DEBUG`.

## Integration points

- Registers as a `struct saa7146_extension` named `Multimedia eXtension Board`.
- Uses the saa7146-vv layer for V4L2 video/VBI registration and standard geometry.
- Instantiates and calls multiple I2C media subdevices on the board-local adapter.
- Exposes V4L2 controls through `dev->ctrl_handler`.
- Optional advanced debug ioctls read/write saa7146 PCI MMIO registers.

## Risks

- Probe fails unless every expected I2C subdevice is present.
- The optional SAA7740 path disables IRQ-driven I2C on detection because the module can disturb the bus; this mutates `extension.flags`.
- Audio and video routing tables are hardware-specific and easy to break if input indices change.
- `mxb_attach()` has some early error paths that release saa7146-vv but may not fully mirror all resources allocated by `mxb_probe()` if future code changes add resources.
- VBI availability depends on saa7146 revision.

## Test/build signals

Build signals include successful compilation with `CONFIG_VIDEO_MXB`, the local media I2C include path, and selected subdrivers. Runtime signals include I2C adapter registration, discovery of SAA7111A/TDA9840/TEA6415C/tuner/two TEA6420 subdevices, V4L2 video registration, optional VBI registration, default tuner frequency programming, successful input/audio/frequency ioctls, and no I2C failures during SAA7740 probing.
