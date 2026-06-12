# Research: sources/linux/drivers/infiniband/core/multicast.c

## Purpose
`multicast.c` implements the RDMA core InfiniBand SA multicast join/leave manager. It serializes multicast membership changes per MGID, shares group state across clients, sends SA MCMemberRecord SET/DELETE queries, handles port events that invalidate memberships, and exposes helpers for querying joined records and constructing AH attributes.

## Important APIs/Data Structures
- Exported APIs are `ib_sa_join_multicast()`, `ib_sa_free_multicast()`, `ib_sa_get_mcmember_rec()`, and `ib_init_ah_from_mcmember()`.
- `struct mcast_device` is per RDMA device and owns an event handler plus per-port `struct mcast_port` entries.
- `struct mcast_port` stores an rb-tree of multicast groups keyed by MGID, a port lock, refcount, and teardown completion.
- `struct mcast_group` stores the active SA record, pending/active member lists, membership counts by join-state bit, current SA query, PKey index, leave state, retry count, and a work item.
- `struct mcast_member` wraps the public `struct ib_sa_multicast` with client pointer, group pointer, list state, join/member/error state, refcount, and completion.
- Group states are `MCAST_IDLE`, `MCAST_BUSY`, `MCAST_GROUP_ERROR`, and `MCAST_PKEY_EVENT`; member states are joining, member, and error.

## Control Flow
- `mcast_init()` creates an ordered workqueue, registers an SA client, and registers `mcast_client` with RDMA core.
- On device add, `mcast_add_one()` allocates per-port multicast state for multicast-capable ports, attaches it as client data, and registers an IB event handler.
- `ib_sa_join_multicast()` allocates a member, takes an SA client reference, acquires or creates the MGID group, and queues the member on the group's pending list.
- `mcast_work_handler()` serially processes one group: it either satisfies compatible joins from existing group state, sends SA join SET queries for new join-state bits, processes error states, sends leave DELETE queries for unused join-state bits, or returns the group to idle.
- `join_handler()` updates the group's SA record from the response, handles MGID changes including the special all-zero MGID duplicate case, stores PKey index, and re-enters the work handler.
- `leave_handler()` retries failed leaves up to the group's retry count before re-entering work.
- `ib_sa_free_multicast()` removes a member, adjusts membership counts if active, queues group work if leaving is required, waits for member completion, drops the SA client reference, and frees the wrapper.
- Port events call `mcast_groups_event()`: port errors, LID changes, and client reregistration mark groups for reset; PKey changes mark them for PKey validation.

## Dependencies
- Uses the SA query layer from `sa.h`, including `ib_sa_mcmember_rec_query()`, `ib_sa_client_get()`, and `ib_sa_client_put()`.
- Uses RDMA device/client/event infrastructure for add/remove and port event handling.
- Uses GID cache helpers, AH attribute helpers, and protocol checks in `ib_init_ah_from_mcmember()`.
- Depends on Linux rb-tree, workqueue, spinlock, completion, refcount, and list primitives.

## Integration Points
- RDMA ULPs call `ib_sa_join_multicast()` and receive completion through their `ib_sa_multicast` callback.
- AH construction for multicast send paths is provided by `ib_init_ah_from_mcmember()`, which translates MCMemberRecord fields to `rdma_ah_attr`.
- The module-level multicast client follows RDMA device lifetime and reacts to core IB events to force applications through reset callbacks.

## Risks
- Join and leave serialization depends on one ordered group work item and careful group/member refcounting; freeing a multicast handle inside callbacks is explicitly supported and must remain safe.
- SA record comparison in `cmp_rec()` determines whether an existing membership can satisfy a new join; mistakes can silently merge incompatible memberships.
- PKey event handling depends on cached `pkey_index` comparison; incorrect handling may either reset valid groups or miss required resets.
- Leave-state accounting is bit based across four membership types; undercounting can leave stale SA memberships, and overcounting can drop active membership.
- The all-zero MGID path allows duplicate rb-tree entries and has special insert behavior.

## Test/Build Signals
- Build coverage needs SA, IB cache, and RDMA core multicast support.
- Runtime tests should cover duplicate joins to the same MGID, incompatible join records, callback-triggered frees, leave after last member, SA join failure, SA leave retry, PKey change, LID change, and AH initialization for both IB and RoCE paths.
- Useful logs or failures include stuck port teardown waiting for refcounts, repeated SA leave failures, or callbacks returning errors that trigger immediate multicast free.
