# Research: sources/linux/drivers/media/v4l2-core/tuner-core.c

## Purpose

This file implements the generic analog TV/FM tuner I2C subdevice driver. It probes tuner-like I2C clients, attaches the appropriate tuner frontend implementation, exposes V4L2 subdev tuner/video operations, manages TV/radio mode and frequency state, and bridges V4L2 analog tuner calls to DVB tuner and analog demod callbacks.

## Important APIs/Data Structures

- Module parameters include `addr`, `no_autodetect`, `show_i2c`, `debug`, `tv_range`, `radio_range`, and standard fixup strings `pal`, `secam`, and `ntsc`.
- `struct tuner` stores the embedded `dvb_frontend`, `i2c_client`, `v4l2_subdev`, global list node, current standard, TV/radio frequencies, audio mode, current mode, mode mask, standby state, chip type, config pointer, and media pads.
- `tuner_probe()` and `tuner_remove()` are the I2C driver lifecycle hooks.
- `set_type()` attaches concrete tuner implementations through `dvb_attach()` or dynamic symbol probing and installs `tuner_analog_ops` when a DVB tuner exposes analog parameters.
- V4L2 subdev operations are grouped in `tuner_core_ops`, `tuner_tuner_ops`, `tuner_video_ops`, and `tuner_ops`.
- Frequency/mode helpers include `check_mode()`, `set_mode()`, `set_freq()`, `set_tv_freq()`, `set_radio_freq()`, and `tuner_fixup_std()`.

## Control Flow

- Probe allocates `struct tuner`, initializes it as a V4L2 I2C subdev, sets default frequencies and stereo audio mode, optionally dumps raw I2C bytes, and autodetects selected addresses for TEA5761, TDA829x/TDA9887, and TEA5767.
- If autodetection does not fully identify the tuner, `tuner_lookup()` checks existing tuner clients on the same adapter to decide which device should own TV and radio modes.
- Probe initializes media-controller pads differently for TDA9887 IF video decoder devices versus normal tuner entities, sets the default mode, calls `set_type()`, adds the tuner to `tuner_list`, and logs supported mode types.
- `set_type()` detaches any prior frontend, attaches the selected concrete tuner module, sets mode mask/config/callbacks, fills analog operations if needed, updates media entity name, and may immediately tune to the stored TV or radio frequency.
- V4L2 tuner calls switch mode with `set_mode()`, clamp and store frequencies in TV units of 1/16 MHz or radio units of 1/16000 MHz, and call analog `set_params()` on the underlying frontend.
- Standard changes call `tuner_fixup_std()` to apply module-parameter PAL/SECAM/NTSC variants before retuning.
- Suspend calls tuner-specific suspend or analog standby; resume calls tuner-specific resume or retunes the previous non-standby mode.

## Dependencies

- I2C client/driver core and `v4l2_i2c_subdev_init()` for subdevice registration.
- V4L2 subdev tuner/video operation contracts and tuner UAPI types such as `struct v4l2_tuner`, `struct v4l2_frequency`, and `v4l2_std_id`.
- DVB frontend/tuner APIs and concrete tuner attach functions from tuner and DVB frontend headers.
- Optional `CONFIG_MEDIA_ATTACH` dynamic symbol lookup and optional `CONFIG_MEDIA_CONTROLLER` pad/entity setup.
- Module firmware/chip-specific attach implementations for Microtune, TDA829x, TEA576x, XC2028, TDA9887, XC5000, TDA18271, XC4000, and simple tuners.

## Integration Points

- Bridge drivers create or discover I2C clients named `"tuner"` and can configure them through `s_type_addr`, `s_config`, and the legacy `TUNER_SET_CONFIG` command path.
- V4L2 ioctl handling in bridge drivers delegates tuner operations to this subdev for frequency, standard, tuner info, audio mode, radio mode, standby, and log status.
- Media-controller graphs expose tuner pads or IF video decoder pads when enabled, allowing analog signal topology to be represented.
- Concrete tuner modules provide the hardware-specific `dvb_tuner_ops` and analog callbacks that this generic wrapper calls.

## Risks

- Autodetection is address-based and conservative but can still misclassify devices that share common tuner addresses.
- Global `tuner_list` is used during probe lookup and assumes I2C core serialization for concurrent add/delete at that moment.
- `set_type()` has many chip-specific attach branches and immediate-tune behavior; adding a tuner with firmware/calibration requirements must set `tune_now` appropriately.
- TV and radio frequency units differ by a factor of 1000. Mixing units across V4L2, DVB, or stored state would tune the wrong frequency.
- Mode mismatch is treated as a no-op in several V4L2 operations to support boards with separate radio and TV tuners, which can hide caller mistakes.

## Test/Build Signals

- Build signal: `CONFIG_VIDEO_TUNER` builds this file as `tuner.o`, and optional media-controller or media-attach configurations must compile both paths.
- Probe signal: module logs show tuner type and supported Radio/TV modes, and `show_i2c=1` can dump raw I2C reads.
- Runtime signal: `VIDIOC_S_FREQUENCY`, `VIDIOC_G_FREQUENCY`, `VIDIOC_G_TUNER`, `VIDIOC_S_TUNER`, `VIDIOC_S_STD`, and `VIDIOC_LOG_STATUS` exercise mode, frequency, standard, signal, and status paths.
- PM signal: suspend/resume should put active tuners into standby or retune after resume without losing stored mode/frequency state.
