# Research: sources/linux/drivers/scsi/aacraid/dpcsup.c

## Purpose

`dpcsup.c` implements deferred/interrupt-side processing for normal AAC command and response queues. It converts firmware queue entries into FIB completions, moves adapter-originated commands and AIFs to the driver's command thread, and provides the common `aac_intr_normal` completion helper used by message-based adapters.

## Important APIs and Data Structures

- `aac_response_normal(struct aac_queue *q)` drains legacy host normal response queues.
- `aac_command_normal(struct aac_queue *q)` drains adapter normal command queues and queues AIF work for the command thread.
- `aac_intr_normal(struct aac_dev *dev, u32 index, int isAif, int isFastResponse, struct hw_fib *aif_fib)` handles message-mode completions and AIF injection.
- `aac_aif_callback` is the recursive callback used by SRC-style `AifRequest` polling.
- The main data structures are `struct aac_queue`, `struct aac_entry`, `struct fib`, `struct hw_fib`, `struct aac_aifcmd`, and the per-FIB state fields `flags`, `done`, `callback`, `callback_data`, and `event_wait`.

## Control Flow

For legacy response queues, `aac_response_normal` locks the queue, repeatedly calls `aac_consumer_get`, decodes the firmware handle from `entry->addr`, frees the queue entry, decrements outstanding command count, and then either handles timed-out FIBs, synthesizes fast-response status, invokes async callbacks, or completes synchronous waiters. It updates `management_fib_count` for synchronous completions and records driver counters.

For adapter-originated commands, `aac_command_normal` reads queue entries, maps them to adapter FIB storage, creates a temporary or heap `struct fib`, and either queues it on `HostNormCmdQueue.cmdq` for `aac_command_thread` or immediately acknowledges it with `aac_fib_adapter_complete` when no AIF thread exists.

For message-mode interrupts, `aac_intr_normal` handles three cases. `isAif == 1` copies or tags an AIF and queues it to the command thread. `isAif == 2` allocates a FIB and sends an `AifRequest` so SRC firmware can return pending AIF data through `aac_aif_callback`. Normal completions decode `index` into `dev->fibs[index]`, decrement outstanding count, apply fast-response handling if needed, and either run callbacks or wake synchronous waiters.

## Dependencies

The file depends on common communication helpers from `commsup.c`, including `aac_consumer_get`, `aac_consumer_free`, `aac_fib_complete`, `aac_fib_free`, `aac_fib_init`, `aac_fib_send`, and `aac_fib_adapter_complete`. It uses queue IDs, FIB flags, AIF commands, status constants, and counters from `aacraid.h`. Linux dependencies are limited to kernel allocation, spinlocks, completions, and block/SCSI-related includes.

## Integration Points

- `rx.c` producer interrupts call `aac_response_normal` and `aac_command_normal`.
- `rx.c` and `src.c` message interrupts call `aac_intr_normal` with decoded completion handles, AIF markers, and fast-response flags.
- `commsup.c`'s `aac_command_thread` consumes the `cmdq` entries queued here.
- Synchronous callers in `commsup.c` depend on this file to complete `event_wait` and decrement `management_fib_count`.
- Async SCSI and management callbacks can be invoked directly from these completion paths, so ownership transfers at callback boundaries.

## Risks

- Callback lifetime is hazardous: comments explicitly note that a FIB cannot be touched after a callback because it may have been freed.
- Completion races with timeout/error handling use `FIB_CONTEXT_FLAG_TIMED_OUT` and `done == 2`; mistakes can double-complete or leak FIBs.
- `aac_intr_normal` has different behavior for native HBA and classic FIBs, so request IDs and flags must be set consistently by send paths.
- AIF allocation occurs with `GFP_ATOMIC`; allocation failure drops/defers firmware events by returning a nonzero status to the interrupt path.
- Legacy queue decoding assumes firmware entry addresses encode a FIB index shifted by two plus fast-response bit.

## Test and Build Signals

Build signals include correct prototypes for common helpers and callback types. Runtime signals include interrupt handlers draining queues without repeated `zero_fibs`, correct async and sync completion counters, no management-FIB underflow, no stale `numpending`, successful AIF delivery to the command thread, and correct behavior when fast responses or timed-out commands complete later.
