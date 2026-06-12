# Research: sources/linux/drivers/infiniband/sw/rxe/rxe_srq.c

## Purpose
`rxe_srq.c` implements shared receive queue validation, creation, modification, resizing, and cleanup for RXE. It provides the queue resources used by QPs that share receive WQEs rather than owning a private RQ.

## Important APIs/Data Structures
- `rxe_srq_chk_init()` validates and normalizes SRQ create attributes.
- `rxe_srq_from_init()` initializes SRQ state, allocates the receive queue, and returns mmap metadata to userspace.
- `rxe_srq_chk_attr()` validates resize and limit changes.
- `rxe_srq_from_attr()` applies resize and limit modifications.
- `rxe_srq_cleanup()` releases the PD ref and queue.

## Control Flow
Create validates max WR/SGE against device limits and minimums, initializes locks and queue sizing, creates a `QUEUE_TYPE_FROM_CLIENT` receive queue, optionally sends mmap and SRQ number data to userspace, then stores the queue in the SRQ. Modify can resize the queue under producer and consumer locks and update the SRQ limit. Cleanup reverses the PD and queue ownership.

## Dependencies
It depends on RXE queue allocation/resizing, vmalloc cleanup, user-copy helpers, SRQ command structures, and RXE device capability limits.

## Integration Points
`rxe_verbs.c` calls these helpers from create/modify/query/destroy SRQ verbs and posts SRQ receives using the same receive WQE format. `rxe_qp.c` stores SRQ refs in QPs. `rxe_resp.c` consumes SRQ WQEs when responding to receive operations.

## Risks
SRQ resize uses a legacy userspace mmap-info address carried in command input, which the source comments call out as awkward. Limit validation must stay consistent with actual queue capacity. Cleanup must not occur while QPs still hold references.

## Test/Build Signals
Tests should create SRQs at min/max limits, post receives, attach QPs, resize with live entries, reject invalid limits, query attributes, and destroy after QP detach. User mmap paths need explicit coverage.
