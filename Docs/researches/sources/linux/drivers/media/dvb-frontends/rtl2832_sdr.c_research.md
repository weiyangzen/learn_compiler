# Research: sources/linux/drivers/media/dvb-frontends/rtl2832_sdr.c

## Purpose

`rtl2832_sdr.c` implements the RTL2832U SDR capture interface as a platform driver layered on top of the RTL2832 DVB demod and USB bridge. It registers a V4L2 SDR video device, configures the demod ADC for raw I/Q capture, controls the RF tuner through DVB or V4L2 subdev hooks, and streams USB bulk data into videobuf2 buffers.

## Important APIs/Data Structures

- `struct rtl2832_sdr_dev` is the central state: platform data, regmap, V4L2/vb2 objects, USB device and URBs, queued buffers, locks, selected ADC/RF frequencies, sample format, controls, and sample-rate accounting.
- `struct rtl2832_sdr_format` describes native `V4L2_SDR_FMT_CU8` and optional emulated `V4L2_SDR_FMT_CU16LE`.
- `bands_adc[]` and `bands_fm[]` expose V4L2 frequency bands for ADC sample rate and RF tuner frequency.
- `rtl2832_sdr_vb2_ops`, `rtl2832_sdr_ioctl_ops`, and `rtl2832_sdr_fops` bind the driver to videobuf2 and V4L2 userspace.
- `rtl2832_sdr_s_ctrl()` handles RF tuner bandwidth controls for tuners that need them in this layer.

## Control Flow

Probe validates platform data, pins the parent module, allocates state, initializes vb2, configures controls based on tuner type, registers `v4l2_device`, and registers a VFL SDR device. Streaming powers the USB bridge/frontend, marks the demod active, powers the tuner, applies RF frequency and ADC sample rate, allocates coherent USB buffers and URBs, then submits the URBs. Each URB completion pulls the next queued vb2 buffer, optionally converts CU8 to CU16LE, timestamps the buffer, completes it, and resubmits the URB. Stop streaming kills/free URBs and coherent buffers, marks queued buffers as error, restores ADC registers, powers down tuner/frontend/bridge, and clears active state.

## Dependencies

The file depends on `rtl2832_sdr.h`, `dvb_usb.h`, V4L2 device/ioctl/control/event APIs, videobuf2 vmalloc, USB URBs through the DVB USB device, regmap, jiffies, math64, and tuner operations or V4L2 subdev tuner calls supplied in platform data.

## Integration Points

It integrates with `rtl2832.c` through the demod regmap and DVB frontend pointer, with the RTL28xx USB bridge through power/frontend callbacks and the USB bulk endpoint, with tuner drivers through either `v4l2_subdev` operations or DVB tuner ops, and with userspace through `/dev/swradio*` V4L2 SDR capture.

## Risks

Several tuner-specific register write sequences assign `ret` repeatedly without checking after each write, so an early failure can be overwritten by a later success. The code assumes USB endpoint `0x81` and bulk buffer sizing match the bridge. Format conversion doubles payload size for CU16LE, so buffer-size accounting must remain aligned. Disconnect handling relies on both V4L2 and vb2 locks to protect `udev`. Some control code expects bandwidth controls to exist for specific tuners.

## Test/Build Signals

Build signals include `CONFIG_DVB_RTL2832`, V4L2, videobuf2, and USB bridge support. Runtime validation should cover video-device registration, `VIDIOC_QUERYCAP`, format enumeration with and without `emulated_formats`, ADC frequency clamping, RF tuning, streamon/streamoff cycles, URB resubmission, clean unplug while streaming, and nonzero SDR payloads at expected sample rates.
