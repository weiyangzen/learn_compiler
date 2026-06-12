# Research: sources/linux/net/sched/act_sample.c

## Purpose
`act_sample.c` implements the tc packet sampling action. It randomly sends a subset of packets to a psample group with metadata such as input/output ifindex, optional truncation size, and optional tc user cookie.

## Important APIs/Data Structures
The action is registered as `act_sample_ops`, kind `sample`, ID `TCA_ID_SAMPLE`. Per-action state in `struct tcf_sample` includes `rate`, `psample_group_num`, RCU pointer `psample_group`, truncation state, and standard tc action fields.

Important functions include `tcf_sample_init()`, `tcf_sample_act()`, `tcf_sample_cleanup()`, `tcf_sample_get_group()`, and `tcf_sample_offload_act_setup()`. Sampling metadata is represented by `struct psample_metadata`.

## Control Flow
Initialization parses `TCA_SAMPLE_PARMS`, required `TCA_SAMPLE_RATE`, required `TCA_SAMPLE_PSAMPLE_GROUP`, and optional truncation size. It creates or replaces the action, validates rate is nonzero, obtains a psample group reference with `psample_group_get()`, validates the control action, and RCU-swaps the group pointer under `tcf_lock`.

At runtime, `tcf_sample_act()` updates stats, reads the configured action and group, and samples only when `get_random_u32_below(rate) == 0`. It fills ingress or egress ifindex metadata, temporarily pushes the MAC header back on eligible ingress devices, copies any action cookie under RCU, sets truncation metadata, calls `psample_sample_packet()`, then restores the skb data pointer.

## Dependencies
The file depends on the psample subsystem, skb ingress state helpers, netdevice ARPHRD types, random number generation, tc action/core APIs, RCU, and flow action offload structures.

## Integration Points
The netlink interface uses sample attributes for rate, group, and truncation. Offload maps to `FLOW_ACTION_SAMPLE` and passes a held psample group reference through `get_psample_group`. User cookies attached to the tc action are included in sampled metadata.

## Risks
Sampling modifies skb data temporarily on ingress, so correct push/pull pairing is essential and skipped for tunnel-like devices via `tcf_sample_dev_ok_push()`. Group reference management must balance `psample_group_get()`, `psample_group_put()`, and offload-held references. Random sampling is probabilistic, so tests must account for rate behavior without assuming exact counts over small samples.

## Test/Build Signals
Build signals include module compilation with psample support and `MODULE_ALIAS_NET_ACT("sample")`. Runtime tests should cover required attribute validation, zero-rate rejection, ingress and egress metadata, truncation size, user cookie export, group replacement cleanup, tunnel-like ingress devices, dump output, and offload setup with destructor behavior.
