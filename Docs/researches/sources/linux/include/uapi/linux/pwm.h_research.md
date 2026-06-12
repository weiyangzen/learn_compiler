# Research: sources/linux/include/uapi/linux/pwm.h

## Purpose
Defines the character-device ioctl ABI for requesting a PWM channel and configuring waveforms.

## Important APIs/Data Structures
`struct pwmchip_waveform` describes a PWM channel waveform with period, duty offset, duty length, and flags. Ioctls include request/free, waveform rounding, get, set rounded, and set exact waveform operations.

Source inventory: 0 struct declarations, 0 named or anonymous enum declarations, 0 macro definitions, and 6 ioctl-style command encodings. Representative structs: `pwmchip_waveform`. Representative enums: none found in this header. Representative macros: `_UAPI_PWM_H_`, `PWM_IOCTL_REQUEST`, `PWM_IOCTL_FREE`, `PWM_IOCTL_ROUNDWF`, `PWM_IOCTL_GETWF`, `PWM_IOCTL_SETROUNDEDWF`, `PWM_IOCTL_SETEXACTWF`.

## Control Flow
Userspace requests a PWM, submits a desired waveform, optionally asks the kernel to round to hardware-supported values, then applies the rounded or exact waveform and eventually frees the channel.

## Dependencies
Includes `linux/ioctl.h` and `linux/types.h`. Direct includes: `linux/ioctl.h`, `linux/types.h`. Include guard: `_UAPI_PWM_H_`. Representative ioctl commands: `PWM_IOCTL_REQUEST`, `PWM_IOCTL_FREE`, `PWM_IOCTL_ROUNDWF`, `PWM_IOCTL_GETWF`, `PWM_IOCTL_SETROUNDEDWF`, `PWM_IOCTL_SETEXACTWF`.

## Integration Points
Used by PWM character-device users, hardware test tools, fan/backlight/control applications, and PWM chip drivers implementing cdev support.

## Risks
Waveform units and exact-versus-rounded semantics are central. Drivers must validate channel ownership and avoid applying unsupported exact values after a failed round.

## Test/Build Signals
Signals include PWM cdev build coverage, ioctl compile tests, request/free lifecycle tests, round/get/set waveform tests, and driver-specific hardware validation.
