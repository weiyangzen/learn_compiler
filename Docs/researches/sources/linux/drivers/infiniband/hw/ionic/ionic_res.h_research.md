# Research: sources/linux/drivers/infiniband/hw/ionic/ionic_res.h

## Purpose
`ionic_res.h` provides lightweight resource-ID allocation helpers and queue-id/bit-index transforms for UDMA-constrained Ionic queue resources. It wraps Linux IDA allocation for generic IDs and defines bit rearrangement helpers that distribute QP/CQ IDs by UDMA queue group.

## Important APIs/Data Structures
The main structure is `struct ionic_resid_bits`, holding an `ida` and maximum resource count. Allocation helpers are `ionic_resid_init()`, `ionic_resid_destroy()`, `ionic_resid_get_shared()`, `ionic_resid_get()`, and `ionic_resid_put()`. Queue mapping helpers are `ionic_bitid_to_qid()` and `ionic_qid_to_bitid()`.

## Control Flow
The IDA helpers initialize, allocate an ID in a caller-specified or full range, and free it. The QID mapping helpers rearrange a logical bit index into firmware queue ID space so lower-half bits enumerate even UDMA queue groups and upper-half bits enumerate odd UDMA queue groups. The inverse helper moves the UDMA bit back to the high bit-index position.

## Dependencies
This header depends on Linux IDA and kernel bit macros. It is included by `ionic_ibdev.h` and used wherever RDMA resources such as DBIDs, PDIDs, AHIDs, MRIDs, QPIDs, and CQIDs are allocated.

## Integration Points
`ionic_ibdev.c` initializes and destroys the resource allocators according to `lif_cfg` counts. Control-path creation/destruction code outside this subset is expected to allocate/free resource IDs and use QID transforms when assigning QP/CQ IDs to a specific UDMA. Datapath code later uses those IDs for xarray lookup, doorbells, and CQE decoding.

## Risks
The IDA wrapper does not validate frees; callers must only return allocated IDs. `ionic_resid_get_shared()` requires `size > min` and uses `size - 1` as an inclusive upper bound. The QID/bitid transform relies on valid `qgrp_shift` and `half_qid_shift`; bad shifts or non-power-of-two queue layouts will misroute queues to the wrong UDMA.

## Test/Build Signals
Build signals are header-only. Useful tests include allocation exhaustion and reuse, shared-range allocation boundaries, round-tripping `qid == ionic_bitid_to_qid(ionic_qid_to_bitid(qid))`, and verifying generated QP/CQ IDs map to expected UDMA groups under firmware queue counts.
