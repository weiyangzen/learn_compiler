# Research: sources/linux/drivers/soc/fsl/qbman/qman_test_api.c

## Purpose
This file implements a functional QMan API test that creates a dynamic frame queue, initializes it, enqueues synthetic frame descriptors, exercises volatile and scheduled dequeue paths, retires the queue, moves it out of service, and destroys it.

## Important APIs/Data Structures
Static state includes test frame descriptors `fd` and `fd_dq`, a `struct qman_fq fq_base` with dequeue, ERN, and FQS callbacks, a wait queue, and completion flags. Helpers include `fd_init()`, `fd_inc()`, `fd_neq()`, and `do_enqueues()`. The test calls `qman_create_fq()`, `qman_init_fq()`, `qman_enqueue()`, `qman_volatile_dequeue()`, `qman_schedule_fq()`, `qman_retire_fq()`, `qman_oos_fq()`, and `qman_destroy_fq()`.

## Control Flow
`qman_test_api()` initializes expected descriptors, creates a dynamic parked FQ, enqueues ten frames, drains all frames with VDQCR, enqueues again, drains partially and then the remainder, enqueues a third batch, schedules the queue for static dequeue, and waits for the DQRR callback to observe completion. It then retires the FQ, waits for the FQS callback, checks for blocked out-of-service state, sends OOS, and destroys the FQ.

## Dependencies
The file depends on QMan test-private access through `qman_test.h`, wait queues, frame descriptor accessors, QMan callback contracts, and valid portal interrupt or polling behavior. It assumes a functional QMan allocator and an affine portal on the executing CPU.

## Integration Points
`qman_test.c` invokes this test when `CONFIG_FSL_QMAN_TEST_API` is enabled. The callbacks validate the behavior of the core portal path in `qman.c`, especially enqueue, DQRR processing, volatile dequeue completion, scheduled dequeue, and retirement message handling.

## Risks
The test uses global static state and is not reentrant. It assumes descriptor ordering and exact descriptor contents except the PPID field. It waits without explicit timeout, so broken dequeue or retirement callbacks can hang module initialization. ERN handling is deliberately unimplemented and treats any ERN as a test failure.

## Test/Build Signals
Success logs `qman_test_api(): Finished`. Failures log the failing QMan API call or descriptor mismatch and trigger `WARN_ON(1)`. A hang around `wait_event()` points to missing DQRR/FQS callback delivery or portal interrupt/polling issues.
