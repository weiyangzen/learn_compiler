# Research: sources/linux/drivers/net/ethernet/mscc/ocelot_police.h

## Purpose

This header defines the common policer configuration contract shared by the Ocelot policing implementation and users such as tc flower/netdev offload code.

## Important APIs/Data Structures

- `enum mscc_qos_rate_mode` describes disabled, line-rate, data-rate, and frame-rate policer modes.
- `struct qos_policer_conf` carries single or dual leaky bucket settings: mode, DLB enable, coupling flag, CIR/CBS, PIR/PBS, and IPG size.
- `qos_policer_conf_set()` is the low-level hardware programming API.
- `ocelot_policer_validate()` is the flow-action validation API for tc police offload.

## Control Flow

The header has no executable flow. It defines the input shape that `ocelot_police.c` converts into ANA policer registers and the validation function that `ocelot_flower.c` and `ocelot_net.c` call before accepting police offloads.

## Dependencies

It includes `ocelot.h` for the core switch type and `<net/flow_offload.h>` for `struct flow_action`, `struct flow_action_entry`, and extack-compatible action metadata.

## Integration Points

The public declarations connect port-level policing in `ocelot_net.c`, VCAP policing in `ocelot_flower.c`, and hardware register programming in `ocelot_police.c`. The enum and struct are Ocelot-specific and should not be exposed directly as Linux UAPI.

## Risks

The comment for `dlb` has a missing closing parenthesis, but behavior is unaffected. Callers must supply units matching the selected mode: kbps/bytes for line and data modes, fps/frames for frame mode. Misusing the units would still compile and only fail if converted values exceed hardware limits.

## Test/Build Signals

Build signals are successful inclusion by `ocelot_police.c`, `ocelot_flower.c`, and `ocelot_net.c`. Runtime signals are covered by police offload validation and rate limiting behavior in those implementation files.
