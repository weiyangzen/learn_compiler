# Research: sources/linux/include/uapi/linux/uinput.h

## Purpose
This header defines the userspace input-device creation ABI for `/dev/uinput`, including device setup, capability bits, absolute-axis setup, and force-feedback request handling.

## Important APIs/Data Structures
`UINPUT_VERSION` and `UINPUT_MAX_NAME_SIZE` define protocol metadata. Structures include `uinput_setup`, `uinput_abs_setup`, `uinput_ff_upload`, `uinput_ff_erase`, and legacy `uinput_user_dev`. Ioctls create/destroy devices, set event/key/relative/absolute/sound/LED/FF/switch/property bits, set physical path, query sysfs name/version, and begin/end force-feedback upload or erase operations. `EV_UINPUT`, `UI_FF_UPLOAD`, and `UI_FF_ERASE` define the synthetic FF event path.

## Control Flow
Userspace configures capabilities with `UI_SET_*`, supplies device identity through `UI_DEV_SETUP`, optionally sets absolute axes with `UI_ABS_SETUP`, then creates the device with `UI_DEV_CREATE`. Force-feedback-capable devices receive `EV_UINPUT` events, answer with begin/end ioctls, and return callback status.

## Dependencies
It includes `linux/types.h` and `linux/input.h`.

## Integration Points
It connects virtual input devices to the kernel input subsystem, evdev consumers, and force-feedback callbacks.

## Risks
Partial setup can be applied even when an ioctl fails. Legacy write-based setup must remain compatible, and FF handshakes can block kernel callbacks until userspace completes them.

## Test/Build Signals
Build signals include compiling uinput tools and checking ioctl encodings. Runtime signals include creating a virtual device, observing it under sysfs/evdev, and exercising FF upload/erase paths when enabled.
