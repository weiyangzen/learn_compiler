# Research: sources/linux/drivers/net/netdevsim/tc.c

## Purpose
This file implements netdevsim TC setup callbacks. It accepts selected qdisc offload commands, provides zeroed stats for taprio and ETS, and delegates TC block setup to the simulator BPF offload path.

## Important APIs/Data Structures
The public API is `nsim_setup_tc`. Local helpers include `nsim_setup_tc_taprio`, `nsim_setup_tc_ets`, `nsim_taprio_stats`, and `nsim_setup_tc_block_cb`. `nsim_block_cb_list` stores flow block callback registrations.

## Control Flow
`nsim_setup_tc` switches on `tc_setup_type`. TAPRIO replace/destroy are accepted, stats fill zero counters, and unknown commands return `-EOPNOTSUPP`. ETS replace/destroy are accepted, stats update zero bytes/packets, and unknown commands fail. TC block setup uses `flow_block_cb_setup_simple` and routes callbacks to `nsim_bpf_setup_tc_block_cb`.

## Dependencies
The file depends on netdevice TC hooks, packet scheduler/classifier headers, flow block callback helpers, and BPF support or stubs from `netdevsim.h`.

## Integration Points
`netdev.c` installs `nsim_setup_tc` as `ndo_setup_tc` for PF and VF devices. BPF TC offload handling is implemented outside this file but invoked through the block callback.

## Risks
The qdisc handlers do not store configuration, so they validate API plumbing rather than scheduling behavior. The global block callback list is shared across simulator devices. BPF-disabled builds return `-EOPNOTSUPP` for block callbacks through the header stub.

## Test/Build Signals
Tests should attach/detach TAPRIO and ETS qdiscs, request stats, attach TC flower/BPF blocks with and without BPF support, and verify unsupported setup types return `-EOPNOTSUPP`.
