# Research: sources/linux/include/net/tc_act/tc_mirred.h

## Purpose
Defines private state and predicates for the TC mirred action, which mirrors or redirects packets to ingress or egress paths/devices.

## Important APIs/data structures
`struct tcf_mirred` embeds `struct tc_action`, egress/ingress mirror/redirect action, block id, MAC-header transmit flag, RCU-protected target `net_device`, device tracker, and list node. Helpers identify egress redirect, egress mirror, ingress redirect, ingress mirror, and return the target device through `tcf_mirred_dev()`.

## Control flow
Configuration sets the target device and action type. Execution redirects or clones packets according to `tcfm_eaction`. Inline predicates let offload and validation paths recognize mirred action flavors without executing them.

## Dependencies
Includes TC action APIs and UAPI mirred definitions. Uses rtnl RCU dereference and netdevice lifetime tracking.

## Integration points
Integrates TC with netdevice forwarding, IFB-style ingress redirection, hardware offload translation, and block-based redirection.

## Risks
Target device lifetime and RCU dereference must be correct. The action flavor must match the direction, or packets can loop or be injected at the wrong hook. Offload paths rely on predicate accuracy.

## Test/build signals
Build coverage comes from `CONFIG_NET_ACT_MIRRED`. Runtime signals include ingress/egress redirect and mirror tests, device unregister handling, block redirect behavior, and offload validation.
