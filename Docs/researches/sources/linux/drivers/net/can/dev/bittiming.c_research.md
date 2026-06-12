# Research: sources/linux/drivers/net/can/dev/bittiming.c

## Purpose
`bittiming.c` validates or fixes CAN bit timing settings supplied by userspace or predefined bitrate tables. It is part of generic SocketCAN netlink support used before controller-specific timing register programming.

## Important APIs/data structures
- `can_sjw_set_default()` fills an unset synchronization jump width.
- `can_sjw_check()` validates SJW against controller and segment limits.
- `can_get_bittiming()` chooses between calculated timing, direct timing fixup, or fixed bitrate validation.
- `can_validate_pwm_bittiming()` validates CAN XL PWM timing constraints.

## Control flow
For bitrate-based requests, `can_get_bittiming()` delegates to `can_calc_bittiming()` when timing constants exist. For raw time-quanta requests, it validates segment ranges, computes BRP from clock and TQ, then fills bitrate/sample point/TQ. For fixed bitrate devices, it checks the requested bitrate against an allowed table.

## Dependencies
- Uses `struct can_priv`, `struct can_bittiming`, `struct can_bittiming_const`, and netlink extack messages from `linux/can/dev.h`.
- Calls `can_calc_bittiming()` from `calc_bittiming.c`.
- Uses CAN XL PWM helper macros/functions exposed through CAN headers.

## Integration points
- Netlink changes in `netlink.c` call `can_get_bittiming()` for nominal, FD data, and XL data timing.
- Controller drivers provide timing constants and `do_set_bittiming()` callbacks to consume validated results.

## Risks
- BRP calculation depends on controller clock accuracy.
- `can_validate_bitrate()` formats an error using `bt->brp` where the text describes bitrate, which is a diagnostic risk.
- PWM validation has multiple coupled constraints and only applies when XL/TMS data has already been configured.

## Test/build signals
- Build requires `CONFIG_CAN_NETLINK`.
- Tests should cover invalid segment ranges, SJW too large, bitrate table rejection, raw TQ fixup, bitrate calculation path, and PWM constraint failures.
