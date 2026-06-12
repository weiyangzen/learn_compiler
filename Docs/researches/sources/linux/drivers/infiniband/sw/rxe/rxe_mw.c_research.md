# Research: sources/linux/drivers/infiniband/sw/rxe/rxe_mw.c

## Purpose
`rxe_mw.c` implements RXE memory window allocation, binding, invalidation, lookup, and cleanup for type 1 and type 2B memory windows.

## Important APIs/Data Structures
Public functions are `rxe_alloc_mw`, `rxe_dealloc_mw`, `rxe_bind_mw`, `rxe_invalidate_mw`, `rxe_lookup_mw`, and `rxe_mw_cleanup`. Important structures include `struct rxe_mw`, `struct rxe_mr`, `struct rxe_qp`, `struct rxe_send_wqe`, MW states (`INVALID`, `FREE`, `VALID`), MW type, rkey, access, address, length, bound MR, and bound QP.

## Control Flow
Allocation takes a PD ref, adds the MW to the pool, assigns an rkey, initializes state based on MW type, initializes a lock, and finalizes the object. Binding resolves MW and optional MR by key, validates supported access flags, locks the MW, enforces type-specific state/PD/length rules and MR access/range rules, updates rkey low bits, access, address, length, bound MR refs and `num_mw`, and for type 2 records a QP ref. Invalidation resolves and locks the MW, rejects invalid/type1 windows, drops QP and MR refs, clears binding fields, and returns type 2 MWs to FREE. Lookup validates rkey, PD, type2 QP ownership, length, access, and valid state.

## Dependencies
The file depends on RXE pool lookup/refcounting, MR key/state/access semantics, QP/PD structures, atomic MR MW count, and spinlocks.

## Integration Points
Bind MW and local invalidate work requests call these helpers from requester/execution paths. Remote access checks can resolve MWs through `rxe_lookup_mw`. MR invalidation checks `mr->num_mw` to prevent invalidating bound MRs.

## Risks
MW correctness is protection-sensitive. Type 1 and type 2 state rules differ, and QP ownership for type 2 must be enforced. Binding updates must maintain MR `num_mw` and refs exactly. Range checks for zero-based versus VA windows must match IB semantics.

## Test/Build Signals
Signals include alloc/dealloc MW, bind type1/type2, bind invalid states, zero-length and NULL MR rejection for type2, unsupported access rejection, lookup access checks, local invalidate of type2 MW, MR invalidation while bound rejection, and cleanup dropping all refs.
