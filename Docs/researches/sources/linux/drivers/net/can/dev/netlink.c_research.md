# Research: sources/linux/drivers/net/can/dev/netlink.c

## Purpose
`netlink.c` implements rtnetlink configuration and reporting for CAN netdevices. It validates and applies control modes, nominal/data bit timing, restart behavior, termination, CAN FD/XL TDC, and CAN XL PWM attributes.

## Important APIs/data structures
- Defines netlink policies for `IFLA_CAN_*`, nested TDC attributes, and nested PWM attributes.
- `can_validate()` performs preflight validation for control mode conflicts, timing dependencies, FD/XL data timing, TDC, and PWM.
- `can_changelink()` applies validated changes to `struct can_priv` and invokes driver callbacks.
- Uses helper routines for ctrlmode, TDC, data bittiming, and PWM changes.

## Control flow
Validation runs before applying link changes. Changes cannot modify control modes or bit timing while the interface is up. Nominal/data timing is copied from netlink, calculated/validated by `can_get_bittiming()`, bounded by transceiver max bitrate, copied into `can_priv`, and programmed through driver callbacks. Restart and termination requests are applied through generic or driver-provided hooks. FD and XL paths handle TDC auto/manual coherence; XL TMS can trigger PWM calculation or validation.

## Dependencies
- Depends on generic timing code in `bittiming.c` and `calc_bittiming.c`.
- Uses state/control string helpers from `dev.c`.
- Requires rtnetlink and CAN UAPI attribute definitions.

## Integration points
- All SocketCAN controller drivers registered through `register_candev()` expose these rtnetlink operations.
- Driver-specific callbacks include `do_set_bittiming`, `fd.do_set_data_bittiming`, `do_set_mode`, and `do_set_termination`.
- User tools such as `ip link set canX type can ...` exercise this path.

## Risks
- The file handles many interdependent modes; FD, XL, TDC, and TMS conflict rules must remain consistent.
- Running interfaces reject timing/mode changes, so users must configure before `ip link set up`.
- Automatic clearing of stale FD/XL fields on mode changes must stay synchronized with new control modes.

## Test/build signals
- Build requires CAN netlink support.
- Tests should cover unsupported ctrlmodes, static ctrlmode requirements, FD/XL dependency errors, TDC manual vs auto conflicts, PWM validation, restart requests, termination selection, and successful rtnetlink dumps.
