# Research: sources/linux/drivers/dpll/dpll_nl.h

## Purpose
This generated header publishes the DPLL generic-netlink family contract inside the kernel. It declares nested-attribute policies, command callback prototypes, lifecycle hooks used by split operations, the multicast group enum, and the family object itself.

## Important APIs/Data Structures
Important declarations are the three nested `nla_policy` arrays, the pre/post-doit hooks `dpll_lock_doit()`, `dpll_pre_doit()`, `dpll_pin_pre_doit()`, `dpll_unlock_doit()`, `dpll_post_doit()`, and `dpll_pin_post_doit()`, the device/pin command handlers, `enum { DPLL_NLGRP_MONITOR }`, and `extern struct genl_family dpll_nl_family`.

## Control Flow
This header itself has no runtime control flow. It defines the interface that lets generated registration code in `dpll_nl.c` call into handwritten logic in `dpll_netlink.c`.

## Dependencies
It includes generic-netlink and netlink headers plus `uapi/linux/dpll.h`. It is generated from the YAML netlink specification and therefore depends conceptually on that schema more than on local handwritten code.

## Integration Points
`dpll_nl.c` includes it to instantiate policies and the family, while `dpll_netlink.c` includes it to implement the declared hooks and request handlers.

## Risks
As with other generated files, the risk is schema/implementation mismatch rather than algorithmic bugs in the header itself. Consumers must not hand-edit it because regeneration would overwrite changes.

## Test/Build Signals
Compile-time validation is the main signal: missing prototypes or mismatched declarations would break `dpll_nl.c` and `dpll_netlink.c`. Runtime behavior is observed through successful generic-netlink registration and dispatch.
