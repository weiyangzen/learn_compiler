# Research: sources/linux/drivers/media/i2c/video-i2c.c

## Purpose
This file provides a V4L2 video-capture interface for I2C thermal array sensors, currently Panasonic AMG88xx and Melexis MLX90640. It turns periodic I2C register reads into videobuf2 capture frames, and also exposes optional hwmon and nvmem integration where supported.

## Important APIs/Data Structures
- `struct video_i2c_data` owns the regmap, selected `video_i2c_chip`, V4L2 device/video node, vb2 queue, capture thread, buffer list, locks, and current frame interval.
- `struct video_i2c_chip` describes per-chip format, size, frame intervals, buffer size, bpp, regmap config, optional nvmem config, setup, transfer, power, and hwmon callbacks.
- `video_i2c_video_qops` provides vb2 queue setup, buffer prepare/queue, start streaming, and stop streaming.
- `video_i2c_ioctl_ops` exposes querycap, input enumeration, format/frame-size/frame-interval enumeration, format setup, stream parameters, and standard vb2 ioctls.

## Control Flow
Probe allocates driver state, selects the chip data from I2C/OF match data, initializes regmap and V4L2 device, sets up locks and the vb2 queue, configures the `video_device`, powers the chip if required, enables runtime PM, optionally registers hwmon and nvmem devices, and registers the video node. Streaming resumes runtime PM, applies the chip-specific frame-rate setup, starts a capture kthread, and drains queued buffers. The kthread wakes at the selected interval, removes a queued buffer, calls the chip transfer callback to read pixels from I2C, timestamps and sequences the buffer, and completes it. Stop streaming stops the thread, autosuspends, and returns any queued buffers with error state.

## Dependencies
- Linux I2C, regmap, kthread/freezer, runtime PM, nvmem, and optional hwmon.
- V4L2 core, `video_device`, videobuf2, and `vb2_vmalloc_memops`.
- Chip-specific register layouts for AMG88xx power/FPS/temperature registers and MLX90640 RAM/EEPROM/control registers.

## Integration Points
- Exposes `/dev/video*` capture nodes with raw thermal pixel formats (`V4L2_PIX_FMT_Y12` or `V4L2_PIX_FMT_Y16_BE`).
- AMG88xx can also register a hwmon temperature input, using runtime PM around thermistor reads.
- MLX90640 can register an nvmem provider for EEPROM calibration data.
- Userspace controls frame cadence through `VIDIOC_S_PARM`, which maps to the nearest supported discrete interval.

## Risks
- Capture timing is software-thread driven and I2C-transfer bound, so slow adapters can miss nominal frame intervals.
- The queue deliberately keeps only active buffers and consumes the newest queued buffer first, which affects latency and dropped-frame behavior.
- Power sequencing delays for AMG88xx are significant; removing them can produce stale or invalid temperature data.
- Optional hwmon/nvmem failures are warnings, but video registration failures must clean up PM, V4L2, regmap, and memory consistently.

## Test/Build Signals
- Build with V4L2, videobuf2 vmalloc, I2C regmap, and optionally HWMON/NVMEM enabled.
- Probe using `panasonic,amg88xx`, `melexis,mlx90640`, or matching I2C IDs should create a video node with one fixed size and format.
- Runtime tests should use `v4l2-ctl --stream-mmap` or read I/O, exercise all frame intervals, suspend/resume while idle and streaming, and verify AMG88xx hwmon plus MLX90640 nvmem registration where configured.
