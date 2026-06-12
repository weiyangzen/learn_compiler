# Research: sources/linux/net/netfilter/ipvs/ip_vs_mh.c

## Purpose

`ip_vs_mh.c` implements the IPVS Maglev hashing scheduler named `mh`. It builds a per-service lookup table from destination permutations and maps a source address, optionally with source port, to a stable destination with minimal remapping when the destination set changes.

## Important APIs/Data Structures

- `struct ip_vs_mh_lookup` is a table slot holding an RCU-protected destination pointer.
- `struct ip_vs_mh_dest_setup` stores per-destination Maglev permutation state: `offset`, `skip`, `perm`, and weighted `turns`.
- `struct ip_vs_mh_state` is per-service scheduler state containing the lookup table, temporary setup array, hash keys, GCD, and shift value.
- `ip_vs_mh_reassign()` rebuilds lookup slots after destination changes.
- `ip_vs_mh_get()` and `ip_vs_mh_get_fallback()` perform direct and fallback lookups.
- Scheduler flags `IP_VS_SVC_F_SCHED_MH_FALLBACK` and `IP_VS_SVC_F_SCHED_MH_PORT` enable fallback and port-sensitive hashing.

## Control Flow

Service initialization allocates `struct ip_vs_mh_state` and the lookup table, initializes deterministic siphash keys, computes destination weight GCD and shift, then calls `ip_vs_mh_reassign()`. Reassignment allocates a temporary setup array, computes each destination's permutation from two hashes, and populates empty lookup slots until the fixed table is full. Destination references are held for assigned slots and released when replaced or reset.

Scheduling chooses the client-side hash address based on packet direction. If the service flag requests port hashing, it extracts the transport source or destination port from TCP, UDP, or SCTP headers. It then uses direct lookup or fallback lookup. Fallback starts from the original hash and probes deterministically for another available destination.

## Dependencies

- Uses `<linux/siphash.h>`, `<linux/bitops.h>`, and `<linux/gcd.h>` for hashing and weight normalization.
- Depends on IPVS service flags, destination references, address helpers, RCU, and scheduler registration.
- Uses `skb_header_pointer()` to read transport ports safely.

## Integration Points

- The scheduler core calls `init_service`, `done_service`, `add_dest`, `del_dest`, `upd_dest`, and `schedule`.
- Destination lifecycle is integrated through `ip_vs_dest_hold()` and `ip_vs_dest_put()`.
- Module exit uses `rcu_barrier()` because service cleanup frees state through RCU callbacks.

## Risks

- `svc->num_dests > IP_VS_MH_TAB_SIZE` fails reassignment with `-EINVAL`.
- Table size is compile-time selected from a prime list; small tables increase collisions and remapping.
- Deterministic hash keys are not random secrets, so this is consistency hashing rather than adversarial hash protection.
- Reassignment can allocate memory on destination changes and can fail with `-ENOMEM`.

## Test/Build Signals

- Builds as the `mh` scheduler module.
- Tests should verify stable mapping, controlled remapping after destination add/delete/update, weighted distribution, fallback behavior, and optional port hashing.
- Debug logs report table allocation, reassignment, unavailable selected servers, and final source-to-destination mapping.
