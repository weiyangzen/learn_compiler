# Research: sources/linux/drivers/net/ethernet/marvell/prestera/prestera_flower.h

## Purpose

This header declares the Prestera TC flower offload interface used by the flow-block dispatcher and matchall priority checks.

## Important APIs and Data Structures

- `prestera_flower_replace()` handles flower filter replacement.
- `prestera_flower_destroy()` handles flower filter deletion.
- `prestera_flower_stats()` fills TC flower stats from hardware counters.
- `prestera_flower_tmplt_create()` and `prestera_flower_tmplt_destroy()` handle chain template lifecycle.
- `prestera_flower_template_cleanup()` removes all template state from a flow block.
- `prestera_flower_prio_get()` returns min/max priorities for a block and chain.

## Control Flow

`prestera_flow.c` dispatches `TC_SETUP_CLSFLOWER` commands to these functions. `prestera_matchall.c` calls `prestera_flower_prio_get()` before installing matchall mirror rules to ensure supported ordering relative to flower filters.

## Dependencies

The header includes `<net/pkt_cls.h>` for `struct flow_cls_offload`. It forward declares `struct prestera_flow_block`, keeping the header focused on the classifier interface.

## Integration Points

- Directly integrated with `prestera_flow.c` as the flower callback backend.
- Shares `struct prestera_flow_block` with flow and matchall code.
- Backed by ACL rules and counters in the implementation.

## Risks

- The API exposes block-level operations but not individual ACL internals; callers must pass the correct `flow_cls_offload` command context.
- Priority queries return errors from ACL ruleset lookup, so matchall code must distinguish `-ENOENT` from real failures.

## Test and Build Signals

- Build signal is successful use from flow and matchall code.
- Runtime signal is that TC flower replace, destroy, stats, template create, and template destroy commands reach the implementation through the flow block callback.
