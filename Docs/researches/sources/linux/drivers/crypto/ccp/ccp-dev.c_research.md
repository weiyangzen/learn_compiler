# Research: sources/linux/drivers/crypto/ccp/ccp-dev.c

## Purpose
This file is the common CCP device-management layer. It maintains the global device list, exports presence/version queries, implements the generic command queue and backlog model, runs per-queue kernel threads, wires suspend/resume behavior, and hands hardware-specific initialization to the selected vdata implementation.

## Important APIs/Data Structures
- Global device registry: `ccp_units`, `ccp_unit_lock`, `ccp_rr`, `ccp_add_device`, `ccp_del_device`, `ccp_get_device`.
- Exported queries: `ccp_present`, `ccp_version`.
- Command queueing: `ccp_enqueue_cmd`, `ccp_do_cmd_backlog`, `ccp_dequeue_cmd`, `ccp_cmd_queue_thread`.
- Device allocation/lifecycle: `ccp_alloc_struct`, `ccp_dev_init`, `ccp_dev_destroy`.
- RNG and suspend helpers: `ccp_register_rng`, `ccp_unregister_rng`, `ccp_trng_read`, `ccp_queues_suspended`, `ccp_dev_suspend`, `ccp_dev_resume`.
- Error reporting: `ccp_log_error` and `ccp_error_codes[]`.

## Control Flow
The device list uses a read/write lock plus a separate round-robin lock to select devices fairly for commands that do not target a specific CCP.

`ccp_enqueue_cmd` chooses a device, validates that a callback is present, appends commands either to the active command list or to a backlog list when queue depth exceeds `MAX_CMD_QLEN`, and wakes an idle queue thread if available. `ccp_cmd_queue_thread` repeatedly sleeps until woken, dequeues the next command, executes it with `ccp_run_cmd`, and schedules a tasklet to invoke the command callback outside the core run path.

`ccp_dev_init` enforces the `max_devs` limit, allocates `struct ccp_device`, chooses queue count, installs vdata, maps register space offsets, calls any vdata setup hook, and then delegates hardware initialization to the version-specific `perform->init`. `ccp_dev_destroy` delegates teardown to `perform->destroy`.

Suspend sets `ccp->suspending`, wakes all queue threads, and waits until each marks itself suspended; resume clears the flag and wakes them back up.

## Dependencies
- Linux module, kthread, interrupt, RNG, CPU, and locking primitives.
- Shared CCP device definitions from `ccp-dev.h`.
- Hardware-specific `ccp_vdata` objects provided by `ccp-dev-v3.c` and `ccp-dev-v5.c`.

## Integration Points
- Exported symbols `ccp_present`, `ccp_version`, and `ccp_enqueue_cmd` are consumed by `ccp-crypto-main.c`.
- Acts as the glue between platform/SP discovery code and hardware-version-specific back ends.
- Supplies RNG and queue-thread infrastructure used regardless of CCP generation.

## Risks
- Command completion is deferred via tasklet and depends on queue-thread/tasklet interplay; ordering bugs would affect every caller.
- Global round-robin device selection ignores per-device load and health beyond presence in the list.
- The `max_devs` guard returns success-without-enable when exceeded, which can hide configuration mistakes.

## Test/Build Signals
- Build signals: exports GPL symbols used by the crypto module and supports module parameters `nqueues` and `max_devs`.
- Runtime signals: device enable/init notices, hwrng registration errors, and suspend/resume wake behavior.
- Validation should cover backlog behavior, command completion callbacks, TRNG reads, multi-device round-robin selection, and suspend/resume queue quiescing.
