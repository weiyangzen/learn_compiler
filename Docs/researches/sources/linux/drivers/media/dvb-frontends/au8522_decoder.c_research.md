# Research: sources/linux/drivers/media/dvb-frontends/au8522_decoder.c

## Purpose
This file implements the AU8522 analog video decoder and V4L2 subdevice side. It supports CVBS and S-Video routing, basic NTSC/PAL-M video standard programming, SIF audio setup, V4L2 controls, and media-controller pads.

## Important APIs/data structures
- `struct au8522_register_config` stores register/value tables for video and audio filter coefficients.
- `filter_coef` and `lpfilter_coef` are mode-indexed coefficient tables.
- `setup_decoder_defaults()`, `au8522_setup_cvbs_mode()`, `au8522_setup_cvbs_tuner_mode()`, and `au8522_setup_svideo_mode()` program analog video paths.
- `set_audio_input()` and `disable_audio_input()` manage SIF/I2S audio.
- V4L2 operation tables `au8522_core_ops`, `au8522_tuner_ops`, `au8522_audio_ops`, `au8522_video_ops`, and `au8522_ops` expose subdevice behavior.
- `au8522_probe()` and `au8522_remove()` register and unregister the I2C V4L2 subdevice.

## Control flow
Probe validates SMBus byte-data support, obtains or creates shared AU8522 state, initializes the V4L2 subdevice, optionally initializes media pads, creates brightness/contrast/saturation/hue controls, sets default NTSC composite/no-audio routing, and opens the tuner I2C gate. Starting stream clears digital tune cache, powers the analog path, programs video routing and decoder defaults, configures audio, and marks analog mode. Stopping stream powers down partially and marks suspend mode. Routing or standard changes update cached state and reprogram the decoder immediately if analog streaming is active.

## Dependencies
The file depends on Linux I2C, V4L2 subdevice/control/media APIs, video standard definitions, delay helpers, and shared AU8522 register/state helpers from `au8522_common.c` through `au8522_priv.h`.

## Integration points
It registers as I2C driver `"au8522"` for analog use and shares state with the digital AU8522 demodulator through the hybrid tuner state mechanism. V4L2 bridge drivers interact through subdevice routing, streaming, tuner, audio, and control ops.

## Risks
Developer notes state that full analog demodulator code is not implemented; the supported use case is CVBS/S-Video input, often from a tuner with its own demodulator. Supported routing is limited and unsupported inputs return `-EINVAL`. Analog and digital mode ownership must stay synchronized with common state or power/gate requests can conflict.

## Test/build signals
Build requires `CONFIG_DVB_AU8522_V4L`, `VIDEO_DEV`, DVB core, and I2C. Runtime signals include successful `"au8522"` I2C probe, V4L2 controls present, media pads initialized when enabled, stream-on programming without I2C errors, valid tuner signal reporting from decoder lock registers, and correct behavior for CVBS/S-Video route changes.
