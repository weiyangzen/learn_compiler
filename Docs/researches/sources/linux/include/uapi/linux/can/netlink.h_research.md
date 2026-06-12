# Research: sources/linux/include/uapi/linux/can/netlink.h

## Purpose
This header defines the rtnetlink control ABI for CAN network devices, including bit timing, controller modes, states, statistics, termination, transceiver delay compensation, CAN XL settings, and PWM-related parameters.

## Important APIs/data structures
Core structures include `can_bittiming`, `can_bittiming_const`, `can_clock`, `can_berr_counter`, `can_ctrlmode`, and `can_device_stats`. `enum can_state` describes controller state transitions. `CAN_CTRLMODE_*` flags cover loopback, listen-only, triple sampling, one-shot, bus-error reporting, CAN FD, non-ISO FD, Classical len8 DLC, restricted mode, CAN XL, XL TDC, and XL transceiver mode switching. Netlink attributes start with `IFLA_CAN_*` entries for timing, state, restart, counters, FD/XL data timing, termination, TDC, extended ctrlmodes, and XL PWM.

## Control flow
User space sends rtnetlink `RTM_SETLINK`/`RTM_GETLINK` requests with `IFLA_CAN_*` attributes. The kernel validates timing and mode attributes, applies device configuration, and reports current state/statistics back through netlink.

## Dependencies
It includes `linux/types.h`; higher-level netlink message framing comes from generic rtnetlink headers outside this file.

## Integration points
`ip link set can...`, CAN device drivers, and network managers use this ABI to configure bitrate, restart behavior, controller features, and FD/XL support. It complements data-plane headers such as `linux/can.h`.

## Risks
Bit timing parameters are hardware constrained and must be validated against `can_bittiming_const`. Some ctrlmode flags are mutually exclusive or device-specific, especially TDC and XL modes. New netlink attributes must preserve enum ordering.

## Test/build signals
Runtime tests should configure vcan or real CAN devices through rtnetlink, read back timing/state/statistics, and verify invalid timing or unsupported modes fail. Build signals include compiling iproute2 CAN support against the enum and struct definitions.
