# Research: sources/linux/include/linux/can/bittiming.h

## Purpose
Defines CAN bit timing, CAN FD/XL transmitter delay compensation, PWM timing constants, and helper APIs for calculating and validating bus timing.

## Important APIs/Data Structures
Important structures are `struct can_tdc`, `struct can_tdc_const`, `struct can_pwm`, `struct can_pwm_const`, and `struct data_bittiming_params`. APIs include `can_calc_bittiming()`, `can_calc_tdco()`, `can_calc_pwm()`, `can_sjw_set_default()`, `can_sjw_check()`, `can_get_bittiming()`, and `can_validate_pwm_bittiming()`.

## Control Flow
When `CONFIG_CAN_CALC_BITTIMING` is enabled, calculation helpers are external implementations. Otherwise stubs report netlink errors and return `-EINVAL`. Inline helpers compute relative TDCO, bit time, minimum time-quanta duration, and nanosecond conversions.

## Dependencies
Includes netdevice and CAN netlink headers.

## Integration Points
Used by CAN network drivers and netlink configuration paths to derive controller register timing for Classical CAN, CAN FD, and CAN XL.

## Risks
Incorrect timing values can prevent bus communication or violate protocol requirements. TDC auto/manual mode masks are mutually exclusive and must be validated with controller capabilities.

## Test/Build Signals
Build varies with `CONFIG_CAN_CALC_BITTIMING`. Tests should cover fixed bitrate tables, calculated timing, SJW validation, TDC modes, PWM validation, and netlink error messages.
