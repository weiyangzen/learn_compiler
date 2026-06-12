# Research: sources/linux/drivers/net/ethernet/chelsio/cxgb4/cxgb4_tc_matchall.c

## Purpose
This file implements TC matchall offload for cxgb4. It supports egress policing through scheduler classes and queue binding, and ingress matchall actions through catch-all IPv4/IPv6 hardware filters.

## Important APIs/Data Structures
- `cxgb4_tc_matchall_replace()`, `cxgb4_tc_matchall_destroy()`, and `cxgb4_tc_matchall_stats()` are public matchall entry points.
- `cxgb4_policer_validate()` restricts police actions to byte-rate policing with drop exceed and pipe/accept conform behavior.
- Egress state uses `struct cxgb4_matchall_egress_entry` to store hardware class, cookie, and state.
- Ingress state uses `struct cxgb4_matchall_ingress_entry` to store two filter specs/TIDs, mirror VI, counters, and state.
- Scheduler helpers allocate/free classes and bind/unbind queues.
- Flower helpers validate/process ingress actions.

## Control Flow
For egress replace, the code validates a single police action, checks link-rate bounds, verifies queues are not bound to incompatible scheduler classes, allocates a CH_RL scheduler class, and binds every Ethernet queue on the port to that class. Destroy unbinds queues and frees the scheduler class.

For ingress replace, the code enforces one active ingress matchall per port, validates actions through flower logic, optionally allocates a mirror VI, then creates one IPv4 and one IPv6 filter matching the PF/VF/VI context. Destroy checks the stored cookie, deletes both filters, frees mirror state, and resets counters. Stats sums counters from both filter types and updates TC stats.

## Dependencies
The file depends on `cxgb4.h`, `cxgb4_tc_matchall.h`, `sched.h`, `cxgb4_uld.h`, `cxgb4_filter.h`, and `cxgb4_tc_flower.h`. It uses TC matchall and flow action APIs plus netlink extack messages.

## Integration Points
It is dispatched by cxgb4 TC setup for matchall blocks. Egress offload integrates with the scheduler subsystem. Ingress offload integrates with filter allocation, mirror VI allocation, and flower action translation.

## Risks
Only one ingress and one egress matchall rule per port are supported. Egress shared blocks are rejected. Cleanup paths call hardware unbind/filter deletion and can return errors during destroy. Stats only cover ingress filters; egress policing stats are not reported here. Rate conversion from bytes/sec to Kbps/bps must avoid overflow for large policy values.

## Test/Build Signals
Tests should cover police action validation, link-rate rejection, queue bind/unbind rollback, ingress mirror redirect setup, cookie mismatch destroy returning `-ENOENT`, and `tc -s` counter updates across both IPv4 and IPv6 catch-all filters.
