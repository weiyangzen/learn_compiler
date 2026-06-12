# Research: sources/linux/drivers/net/can/dev/calc_bittiming.c

## Purpose
`calc_bittiming.c` calculates CAN bit timing parameters from a target bitrate and optional sample point. It also calculates transmitter delay compensation offset and CAN XL PWM defaults.

## Important APIs/data structures
- `can_calc_bittiming()` searches valid BRP and segment combinations under `struct can_bittiming_const`.
- `can_calc_tdco()` computes automatic TDC offset when controller capabilities and data BRP allow it.
- `can_calc_pwm()` derives CAN XL PWM symbol timing from XL data timing and nominal timing.
- Internal sample point helpers select NRZ or PWM defaults and update tseg1/tseg2 choices.

## Control flow
The bit timing search iterates total segment counts, computes valid BRP candidates, evaluates bitrate error, then sample point error, and stops early on exact match. It rejects results over 5 percent error, fills real timing fields, defaults/checks SJW, and records the achieved bitrate. TDC and PWM helpers are invoked by netlink logic after data timing has been calculated.

## Dependencies
- Uses units helpers and SocketCAN timing helpers from `linux/can/dev.h`.
- Called by `can_get_bittiming()` in `bittiming.c`.
- Relies on controller-provided timing constants in `struct can_priv`.

## Integration points
- All drivers that expose bittiming constants through SocketCAN can rely on this generic algorithm rather than implementing their own search.
- CTU, CC770, dummy CAN, and ESDACC provide constants that flow through this calculation before their `do_set_bittiming()` callbacks.

## Risks
- The search favors lower/equal sample points to the requested reference; edge cases may surprise users expecting nearest absolute sample point.
- TDC auto only enables for data BRP 1 or 2 per ISO constraints.
- PWM calculation can fail if XL bit time cannot be divided into legal PWM symbols.

## Test/build signals
- Built with `CONFIG_CAN_CALC_BITTIMING`.
- Test signals include exact bitrate matches, bounded-error matches, high-error rejection, SJW validation failures, TDC auto enable/disable, and CAN XL PWM derivation.
