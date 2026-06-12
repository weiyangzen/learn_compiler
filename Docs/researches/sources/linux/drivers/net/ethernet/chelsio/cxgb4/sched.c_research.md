# Research: sources/linux/drivers/net/ethernet/chelsio/cxgb4/sched.c

## Purpose
This file manages cxgb4 hardware scheduling classes. It allocates and frees firmware scheduler classes and binds either Ethernet queues or ETHOFLD flow contexts to those classes for TC matchall and MQPRIO offloads.

## Important APIs/Data Structures
- `cxgb4_sched_class_alloc()` allocates or reuses a scheduler class based on `ch_sched_params`.
- `cxgb4_sched_class_free()` resets and marks an unused scheduler class free.
- `cxgb4_sched_class_bind()` and `cxgb4_sched_class_unbind()` bind/unbind `SCHED_QUEUE` or `SCHED_FLOWC` entities.
- `cxgb4_sched_queue_lookup()` finds the class currently bound to a netdev TX queue.
- `t4_init_sched()` allocates a per-port `sched_table`.
- `t4_cleanup_sched()` unbinds active classes and frees per-port tables.
- Internal queue entries and flowc entries are kept in each class `entry_list` with a refcount.

## Control Flow
Class allocation validates scheduling capability and class id, then for flow mode tries to find an existing active class with identical parameters. If none exists, it finds an unused class, sends a firmware scheduler add command, records the parameters, and marks it active.

Binding validates the requested class and dispatches by type. Queue binding unbinds any previous class for the SGE Ethernet TX queue context id, sends a firmware DMAQ scheduling-class parameter, links a queue entry to the class, and increments refcount. Flowc binding similarly unbinds previous state, sends an ETHOFLD flowc update, links the entry, and increments refcount. Unbind paths reverse firmware binding, remove list entries, and free the class when refcount reaches zero.

## Dependencies
The file depends on kernel module/netdevice APIs and driver headers `cxgb4.h` and `sched.h`. It calls firmware helpers `t4_sched_params()`, `t4_set_params()`, `t4_get_link_params()`, and ETHOFLD flowc send helpers.

## Integration Points
TC matchall uses queue binding for egress policing. TC MQPRIO uses flowc binding for ETHOFLD queues. Adapter port initialization creates `sched_table` objects, and teardown calls `t4_cleanup_sched()`.

## Risks
`t4_sched_class_unbind_all()` iterates lists while unbind functions delete current entries; list-safe iteration would be safer if multiple entries exist. Class free resets max rate based on current link speed and falls back to 100 Gbps. Shared class reuse is allowed only for flow mode, so parameter comparisons must ignore requested class id consistently.

## Test/Build Signals
Signals include class allocation/free firmware commands, queue and flowc bind/unbind success, class reuse for identical flow parameters, automatic class free at zero refcount, and cleanup removing all active entries without list corruption.
