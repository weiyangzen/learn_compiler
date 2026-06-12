# Research: sources/linux/include/uapi/linux/ptp_clock.h

## Purpose
Defines the Precision Time Protocol hardware-clock character-device ioctl ABI and event structures.

## Important APIs/Data Structures
Key structures include `ptp_clock_time`, `ptp_clock_caps`, `ptp_extts_request`, `ptp_perout_request`, `ptp_sys_offset`, `ptp_sys_offset_extended`, `ptp_sys_offset_precise`, `ptp_pin_desc`, and `ptp_extts_event`. Ioctls cover capability queries, external timestamping, periodic output, PPS enable, system-offset sampling, pin functions, mask controls, and precise/extended offset reads.

Source inventory: 0 struct declarations, 0 named or anonymous enum declarations, 0 macro definitions, and 22 ioctl-style command encodings. Representative structs: `ptp_clock_time`, `ptp_clock_caps`, `ptp_extts_request`, `ptp_perout_request`, `ptp_sys_offset`, `ptp_sys_offset_extended`, `ptp_sys_offset_precise`, `ptp_pin_desc`, `ptp_extts_event`. Representative enums: `ptp_pin_function`. Representative macros: `_PTP_CLOCK_H_`, `PTP_ENABLE_FEATURE`, `PTP_RISING_EDGE`, `PTP_FALLING_EDGE`, `PTP_STRICT_FLAGS`, `PTP_EXT_OFFSET`, `PTP_EXTTS_EDGES`, `PTP_EXTTS_VALID_FLAGS`, `PTP_EXTTS_V1_VALID_FLAGS`, `PTP_EXTTS_EVENT_VALID`, `PTP_PEROUT_ONE_SHOT`, `PTP_PEROUT_DUTY_CYCLE`, `PTP_PEROUT_PHASE`, `PTP_PEROUT_VALID_FLAGS`, `PTP_PEROUT_V1_VALID_FLAGS`, `PTP_MAX_SAMPLES`.

## Control Flow
Userspace opens a PTP clock device, queries capabilities, configures timestamp or output channels, reads events, and issues offset ioctls that capture device/system time tuples for clock synchronization.

## Dependencies
Includes `linux/ioctl.h` and `linux/types.h`; structs use fixed-width time fields and explicit channel/function values. Direct includes: `linux/ioctl.h`, `linux/types.h`. Include guard: `_PTP_CLOCK_H_`. Representative ioctl commands: `PTP_CLOCK_GETCAPS`, `PTP_EXTTS_REQUEST`, `PTP_PEROUT_REQUEST`, `PTP_ENABLE_PPS`, `PTP_SYS_OFFSET`, `PTP_PIN_GETFUNC`, `PTP_PIN_SETFUNC`, `PTP_CLOCK_GETCAPS2`, `PTP_EXTTS_REQUEST2`, `PTP_PEROUT_REQUEST2`, `PTP_ENABLE_PPS2`, `PTP_SYS_OFFSET2`, `PTP_PIN_GETFUNC2`, `PTP_PIN_SETFUNC2`, `PTP_MASK_CLEAR_ALL`, `PTP_MASK_EN_SINGLE`.

## Integration Points
Used by linuxptp, PHC drivers, NIC timestamping support, PPS consumers, and time synchronization services.

## Risks
Timestamp layout and ioctl numbers are stable ABI. Sample-count limits, unioned perout start/phase fields, and pin-channel validation are common compatibility hazards.

## Test/Build Signals
Signals include linuxptp compile compatibility, PTP selftests, ioctl round trips on PHC devices, offset sample validation, PPS/external timestamp tests, and 32-bit compat checks.
