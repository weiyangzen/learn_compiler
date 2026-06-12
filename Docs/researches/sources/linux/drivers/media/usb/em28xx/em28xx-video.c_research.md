# Research: sources/linux/drivers/media/usb/em28xx/em28xx-video.c

## Purpose

This file implements the em28xx analog V4L2 extension. It registers video, VBI, and radio nodes, configures bridge video formats and scaling, binds analog subdevices, handles V4L2 ioctls and controls, manages vb2 queues, and parses USB analog payloads into video/VBI buffers.

## Important APIs/Data Structures

- Static `format[]` maps V4L2 pixel formats to em28xx output-format register values and bit depths.
- `em28xx_v4l2` state in `em28xx.h` stores the V4L2 device, controls, video/radio/VBI devices, vb2 queues, current format/norm/frequency, scaler factors, VBI geometry, and capture state.
- `em28xx_video_qops` handles video vb2 setup, prepare, queue, start, and stop; VBI uses `em28xx_vbi_qops` from `em28xx-vbi.c`.
- `em28xx_urb_data_copy()` is the analog URB callback, dispatching to EM28xx or EM25xx frame parsers.
- `video_ioctl_ops`, `radio_ioctl_ops`, and `em28xx_v4l_fops` expose userspace operations through V4L2.
- `v4l2_ops` registers this module as the `EM28XX_V4L2` extension.

## Control Flow

Module initialization registers the V4L2 extension. Per-device initialization skips audio-only or no-video devices, allocates `struct em28xx_v4l2`, registers a `v4l2_device`, creates a control handler, instantiates I2C subdevices for decoders, tuners, audio chips, and cameras, initializes audio, sets default norm/format/input, registers video/VBI/radio devices, optionally creates media-controller entities, and initializes vb2 queues.

Userspace open goes through `em28xx_v4l2_open()`, maps the file type to video/VBI/radio, initializes analog mode for the first user, wakes I2C subdevices, and increments device and V4L2 references. Close releases vb2 state, places tuners in standby for the last user, switches to suspend mode, resets the USB alternate setting, and drops references.

Format and standard ioctls validate dimensions, choose scaler values, set output format registers, configure VBI capture registers, and notify subdevices of standard changes. Input and tuner ioctls route video/audio muxes and tuner frequency changes.

Streaming starts through `em28xx_start_analog_streaming()`, which claims a video or VBI resource, chooses USB alternate setting and packet size, wakes subdevices, starts analog URBs, sets tuner frequency, and enables subdevice streaming. URB callbacks parse frame headers, get queued buffers, copy video or VBI payloads, and complete buffers. Stop disables subdevice streaming, uninitializes analog URBs for the last streaming user, and returns queued buffers with error state.

## Dependencies

- Shared register definitions and structures come from `em28xx.h`, `em28xx-reg.h`, and `em28xx-v4l.h`.
- V4L2 and vb2 APIs provide device registration, ioctls, file operations, controls, subdevice calls, event subscription, and vmalloc-backed queues.
- USB APIs provide interface alternate setting and endpoint packet-size behavior.
- I2C subdevice helpers instantiate tuner, decoder, audio, and camera subdevices through the adapters registered by `em28xx-i2c.c`.
- Core em28xx helpers handle mode switching, URB setup/teardown, GPIO, audio setup, AC97 access, and media-controller integration.

## Integration Points

- Registers as the `EM28XX_V4L2` extension and coordinates with other extensions through `dev->lock`, `dev->ref`, and `em28xx_set_mode()`.
- Shares analog URB ownership with the VBI queue and uses resource bits to prevent incompatible video/VBI stream combinations.
- Calls into V4L2 subdevices for routing, standard detection, tuner setup, frame intervals, and stream enablement.
- Provides radio support when board metadata declares an analog radio input.
- Updates bridge registers defined in `em28xx-reg.h` for image controls, scaler, capture window, VBI location, XCLK, and output format.

## Risks

- Video and VBI share one analog USB pipeline; incorrect `streaming_users` or resource handling can stop URBs while another queue is active.
- URB frame parsing is hardware-family-specific. EM28xx and EM25xx headers differ, and bulk versus isochronous behavior is called out as subtly different.
- Format changes must be blocked while vb2 queues are busy; otherwise userspace buffers can no longer match programmed frame geometry.
- Many operations call into subdevices and bridge registers while holding `dev->lock`, so ordering changes can introduce deadlocks or stale hardware state.
- Disconnect and finalization paths must avoid touching removed USB devices while still unregistering V4L2 nodes and freeing references.

## Test/Build Signals

- Build signals include V4L2, vb2, tuner, media-controller, and em28xx extension symbols resolving.
- Runtime success logs video, VBI, and radio device registration and "V4L2 extension successfully initialized".
- Userspace smoke tests include `VIDIOC_QUERYCAP`, format enumeration, standard changes, input switching, tuner frequency set/get, `REQBUFS/QBUF/STREAMON`, read/mmap capture, and radio ioctls where applicable.
- URB diagnostics from `print_err_status()` and oversized-frame logs are useful capture failure signals.
- Suspend should stop URBs; resume currently logs only and relies on later open/streaming paths to reconfigure as needed.
