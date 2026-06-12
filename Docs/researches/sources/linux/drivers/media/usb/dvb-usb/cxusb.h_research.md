# Research: sources/linux/drivers/media/usb/dvb-usb/cxusb.h

## Purpose

`cxusb.h` is the shared private header for the Conexant DVB USB driver and its Medion analog extension. It defines bridge command constants, video transfer sizing, BT.656 reference-code masks, private state structures, Medion analog/video parser structures, debug bits, and cross-file function declarations.

The header is the contract between `cxusb.c` and `cxusb-analog.c`, and also adapts the analog entry points to build-time configuration through inline stubs when analog support is disabled.

## Important APIs And Data Structures

Bridge commands include GPIO, I2C, power, streaming, IR, analog mode, and digital mode opcodes. The `MAX_XFER_SIZE` value caps bridge command transfer buffers at 80 bytes and is used by `cxusb_ctrl_msg()` and the I2C implementation.

Video constants define the Medion analog URB strategy: `CXUSB_VIDEO_URBS`, `CXUSB_VIDEO_URB_MAX_SIZE`, `CXUSB_VIDEO_PKT_SIZE`, `CXUSB_VIDEO_MAX_FRAME_PKTS`, and `CXUSB_VIDEO_MAX_FRAME_SIZE`.

`struct cxusb_state` stores common bridge-private state: GPIO cached writes and refresh flags, optional demod/tuner I2C clients, the shared USB command buffer, a stream mutex, cached frontend lock status, and a saved frontend status callback.

`struct cxusb_medion_dev` embeds `struct cxusb_state` as its first member so common code can treat Medion private data as `cxusb_state`. Under `CONFIG_DVB_USB_CXUSB_ANALOG`, it also stores the Medion V4L2 device, analog subdevices, video/radio nodes, analog locks, vb2 queue, format/norm/input state, auxiliary buffer, isochronous URBs, work item, BT.656 parser state, active vb2 buffer, sequence counter, buffer list, and release completion.

`struct cxusb_medion_auxbuf` is a linear payload accumulator for isochronous packets. `struct cxusb_bt656_params` stores parser mode, frame mode, source position, current line, current line sample count, and destination buffer pointer. `struct cxusb_medion_vbuffer` wraps `vb2_v4l2_buffer` with a list node.

The declared cross-file APIs are `cxusb_ctrl_msg()`, `cxusb_medion_analog_init()`, `cxusb_medion_register_analog()`, `cxusb_medion_unregister_analog()`, `cxusb_medion_get()`, and `cxusb_medion_put()`.

## Control Flow

The header does not execute control flow directly, but it shapes the driver flow. `cxusb.c` uses `cxusb_state` for normal devices and `cxusb_medion_dev` for Medion devices. Because the common state is first in the Medion structure, shared bridge logic can access common fields through `d->priv`.

Analog support is conditional. When `CONFIG_DVB_USB_CXUSB_ANALOG` is enabled, real analog registration and initialization functions are available from `cxusb-analog.c`. Otherwise, analog initialization returns `-EINVAL`, registration is a no-op success, and unregister is a no-op, allowing the core driver to build without the analog implementation.

BT.656 constants in this header control the parser in `cxusb-analog.c`: it scans for the `0xff 0x00 0x00` preamble and decodes field, VBI, and SAV/EAV state from the fourth byte.

## Dependencies

The header includes Linux completion, I2C, list, mutex, USB, and workqueue headers, plus V4L2 and videobuf2 headers needed for the Medion analog structure fields. It includes `dvb-usb.h` after setting `DVB_USB_LOG_PREFIX` to `cxusb`.

Consumers depend on media core types such as `struct v4l2_device`, `struct v4l2_subdev`, `struct video_device`, `struct vb2_queue`, and `struct vb2_v4l2_buffer`. The analog fields are guarded by Kconfig, but many included type declarations remain part of this header's compile environment.

## Integration Points

`cxusb.c` includes this header for all bridge constants, debug flags, private-state definitions, and Medion ownership/analog declarations. `cxusb-analog.c` includes it for the shared Medion device structure, command constants, BT.656 masks, and `cxusb_vprintk()` macro.

The debug macro `cxusb_vprintk()` integrates the module debug parameter from `cxusb.c` with V4L2 logging in the analog path. It assumes `dvbdev->priv` points to `struct cxusb_medion_dev`, so it is appropriate for Medion analog contexts rather than arbitrary cxusb devices.

## Risks

The requirement that `struct cxusb_medion_dev.state` remains the first member is explicit and important. Moving it would break casts or assumptions in common code that accesses Medion private data as `struct cxusb_state`.

Changing command opcodes, bit masks, or transfer-size constants affects hardware protocol compatibility. Some command definitions are documented as guesses, so there may not be an external specification to validate against.

The analog fields create a broad dependency surface in a shared header. Changes to V4L2 or vb2 types can affect compilation even though analog behavior is only one subset of the driver.

The analog stubs allow non-analog builds to compile, but they also mean probe behavior differs by Kconfig. Any caller expecting real analog registration must account for the disabled configuration.

## Test And Build Signals

Build signals include successful compilation with `CONFIG_DVB_USB_CXUSB_ANALOG=y/m` and with it disabled. The enabled build verifies that V4L2/vb2 field types and analog function declarations match `cxusb-analog.c`; the disabled build verifies that inline stubs satisfy `cxusb.c`.

Static review signals include preserving `cxusb_medion_dev.state` as the first member, keeping `MAX_XFER_SIZE` consistent with command-buffer allocation, and keeping debug bit names aligned with `cxusb_vprintk(dvbdev, LVL, ...)` call sites.
