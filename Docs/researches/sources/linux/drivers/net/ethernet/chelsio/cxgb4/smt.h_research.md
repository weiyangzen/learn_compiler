# Research: sources/linux/drivers/net/ethernet/chelsio/cxgb4/smt.h

## Purpose
This header declares the cxgb4 Source MAC Table software model and the public SMT helper APIs used by switch-filter code and CPL reply handling.

## Important APIs/Data Structures
- `SMT_STATE_SWITCHING`, `SMT_STATE_UNUSED`, and `SMT_STATE_ERROR` describe software entry lifecycle.
- `SMT_SIZE` fixes the software table at 256 entries.
- `struct smt_entry` stores state, hardware/software index, PF/VF value, source MAC, reference count, and a spinlock protecting entry updates.
- `struct smt_data` stores the table size, a table-wide rwlock, and a flexible array `smtab[]` marked with `__counted_by(smt_size)`.
- Declared APIs: `t4_init_smt()`, `cxgb4_smt_alloc_switching()`, `cxgb4_smt_release()`, and `do_smt_write_rpl()`.

## Control Flow
The header itself has no runtime control flow. It defines the contract used by `smt.c`: initialize an SMT table, allocate or reuse switching entries keyed by source MAC, release references when filters no longer need an entry, and process asynchronous CPL write replies.

## Dependencies
- Linux spinlock, Ethernet address, and atomic headers.
- Forward declarations for `struct adapter` and `struct cpl_smt_write_rpl`.
- `struct net_device` is used in a prototype via included kernel networking context rather than declared directly in this header.

## Integration Points
- Included by `smt.c` for implementation.
- Included by other cxgb4 modules that need to allocate SMT entries for switch filters or dispatch SMT write replies.
- Mirrors the L2 table style noted in the comment, so maintainers should expect similar locking and lifecycle patterns to the cxgb4 L2T code.

## Risks
- `refcnt` is a plain `int`, not `refcount_t`; correctness depends on holding the entry lock and balanced caller release.
- `SMT_SIZE` is hard-coded. If firmware or a future chip exposes a different table size, both software allocation and CPL programming assumptions need review.
- Entry state alone does not encode whether a hardware write completed successfully; callers must tolerate asynchronous error marking.

## Test/Build Signals
- Compile coverage verifies the flexible-array allocation users and prototypes match `smt.c`.
- Static analysis should focus on refcount balance, lock coverage, and callers checking for `NULL` allocation when the table is full.
