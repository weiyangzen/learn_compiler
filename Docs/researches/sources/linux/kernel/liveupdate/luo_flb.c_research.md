# Research: sources/linux/kernel/liveupdate/luo_flb.c

## Purpose
`luo_flb.c` implements File-Lifecycle-Bound global data for LUO. FLBs let multiple preserved files share one global preserved object, such as subsystem-wide state, with reference-counted preserve, retrieve, and finish callbacks.

## Important APIs and Data Structures
Private state lives in `struct luo_flb_private` embedded in public FLB objects through private accessors. `struct luo_flb_link` links file handlers to FLBs. `luo_flb_global` tracks incoming/outgoing serialized headers and the global FLB registry. Public APIs include `liveupdate_register_flb()`, `liveupdate_unregister_flb()`, `liveupdate_flb_get_incoming()`, and `liveupdate_flb_get_outgoing()`.

## Control Flow
When a file is preserved, `luo_flb_file_preserve()` walks its FLB dependencies. The first dependent file triggers the FLB `preserve()` callback and stores outgoing data/object; later files increment the count. Unpreserve and finish run dependencies in reverse order and call callbacks only when the count reaches zero. Incoming retrieval locates serialized FLB data by compatible string and calls `retrieve()` on demand.

## Dependencies
The file depends on LUO registration locking, module refs, KHO-preserved serialized headers, libfdt, list-private helpers, and liveupdate FLB operation structs.

## Integration Points
`luo_file.c` calls FLB preserve/unpreserve/finish around each preserved file. `luo_core.c` calls setup and serialization helpers for outgoing and incoming LUO FDT trees. File handlers register their FLB dependencies after handler registration.

## Risks
Reference count imbalance can leak or prematurely finish shared state. Registration requires unique compatible strings and maximum serialized capacity. Lazy private initialization uses spinlock and acquire/release ordering, so direct private-field access outside helpers would be unsafe.

## Test/Build Signals
Tests should verify first/last callback behavior, rollback when one FLB preserve fails, duplicate registration rejection, incoming lazy retrieve, finish of unretrieved FLBs, and serialization counts in the outgoing FLB header.
