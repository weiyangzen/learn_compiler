# Research: sources/linux/net/sched/act_gact.c

## Purpose
This file implements the generic tc action (`gact`), returning configured tc control actions such as pass, drop, trap, goto, reclassify, or pipe. With probability support it can choose an alternate action randomly or deterministically.

## Important APIs/Data Structures
- `tcf_gact_init()` creates/replaces actions.
- `tcf_gact_act()` returns the selected action for each packet.
- Optional `gact_net_rand()` and `gact_determ()` implement probabilistic behavior.
- `tcf_gact_offload_act_setup()` maps supported actions to flow-action IDs.
- `act_gact_ops` registers kind `"gact"`.

## Control Flow
Initialization parses `TCA_GACT_PARMS` and optional `TCA_GACT_PROB`, allocates or finds the action through IDR, validates the main control action and fallback constraints, then updates action/probability fields under lock. Runtime reads the configured action, optionally applies random/deterministic fallback selection, updates stats, counts drops for `TC_ACT_SHOT`, updates lastuse, and returns the action.

## Dependencies
The file depends on tc action core, netlink policies, optional `CONFIG_GACT_PROB`, random number generation, per-net action state, and flow offload action IDs.

## Integration Points
`gact` is a foundational action used in classifier action lists and hardware offload. It registers through `tcf_register_action()` and is built by `CONFIG_NET_ACT_GACT`.

## Risks
Probability fields rely on memory barriers to keep `tcfg_pval` visible before `tcfg_ptype`. Some tc actions are not supported for hardware offload and correctly return `-EOPNOTSUPP`.

## Test/Build Signals
Build with and without `CONFIG_GACT_PROB`. Tests should cover action return values, drop stats, probability modes, replace/bind handling, dump output, module init logging, and offload translation errors.
