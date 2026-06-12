# Research: sources/linux/drivers/infiniband/core/security.c

## Purpose

`security.c` applies Linux security module checks to InfiniBand QP PKey usage and MAD agent access. It tracks which QPs use which port/PKey indexes, revalidates them when cached PKey data changes, moves unauthorized QPs to error, and enforces subnet-management permissions for SMI MAD agents.

## Important APIs/Data Structures

- `struct ib_qp_security` holds per-QP security state, mutex, LSM security blob, tracked port/PKey settings, shared-QP list, destroy state, and error completion tracking.
- `struct ib_ports_pkeys` stores main and alternate `ib_port_pkey` settings.
- `struct pkey_index_qp_list` groups QPs by device port and PKey index.
- QP APIs include `ib_create_qp_security()`, `ib_open_shared_qp_security()`, `ib_security_modify_qp()`, and destroy begin/abort/end helpers.
- MAD APIs include `ib_mad_agent_security_setup()`, `ib_mad_agent_security_cleanup()`, `ib_mad_agent_security_change()`, and `ib_mad_enforce_security()`.

## Control Flow

QP security is allocated only for devices with InfiniBand ports. On QP modify, non-special QPs with port/PKey changes build a prospective `ib_ports_pkeys`, insert it into port PKey lists, run `security_ib_pkey_access()` for the real QP and shared QPs, then call the provider `modify_qp` operation. If modify fails, the new list entries are removed; if it succeeds, old settings are removed and replaced.

When cache data changes, `ib_security_cache_change()` walks affected PKey indexes. Unauthorized QPs are staged on a temporary list, then each QP security mutex is taken and `qp_to_error()` transitions the real QP to `IB_QPS_ERR` and emits fatal QP events for real and shared handles.

Destroy begin removes tracked entries and marks the QP as destroying so concurrent error processing will not touch invalid QP pointers. Abort restores list membership and rechecks permissions. End waits for outstanding error-list processing and frees security state.

## Dependencies

- LSM hooks: `security_ib_alloc_security()`, `security_ib_free_security()`, `security_ib_pkey_access()`, and `security_ib_endport_manage_subnet()`.
- RDMA cache helpers for PKey and subnet prefix lookups.
- Core QP modification, event handler, list, mutex, spinlock, atomic, and completion primitives.
- MAD private structures from `mad_priv.h`.

## Integration Points

QP creation, modification, shared-QP open/close, destruction, PKey cache updates, and MAD agent registration all call into this file. It mediates between RDMA core object state and LSM policy decisions, and feeds violations back into normal RDMA event/error handling.

## Risks

- PKey list insertion happens before permission checking to avoid missing concurrent cache updates; this ordering requires careful unwind on errors.
- Destroy races with cache-change error processing are handled with counters and completions; missed completions could deadlock destroy.
- Shared QPs inherit enforcement through the real QP's shared list, so list corruption can under-enforce or over-enforce policy.
- Special QPs are excluded from normal QP PKey tracking but MAD SMI access is separately controlled by subnet-management permissions.

## Test/Build Signals

- Build signals include successful calls from QP and MAD core paths to the exported/non-exported security hooks.
- Policy tests should deny and allow PKeys, then verify modify return codes and QP error transitions after cache changes.
- Destroy stress tests should race QP teardown with PKey cache updates and verify no hangs on `error_complete`.
- MAD tests should verify SMI agent setup requires endport subnet-management permission and non-SMI MADs enforce PKey access.
