# Research: sources/linux/drivers/net/ethernet/pensando/ionic/ionic_main.c

## Purpose

`ionic_main.c` provides module metadata and the central firmware-command plumbing for the Ionic driver. It maps firmware status codes to Linux errno values, names opcodes/statuses for diagnostics, services AdminQ and NotifyQ completions, posts and waits for AdminQ commands, waits for device-command register operations, and performs top-level device/port identify/init/reset plus module init/exit.

## Important APIs/Data Structures

- `ionic_error_to_errno()` translates `enum ionic_status_code` into Linux errors and is exported in the `NET_IONIC` namespace.
- `ionic_adminq_post()`, `ionic_adminq_wait()`, `ionic_adminq_post_wait()`, and `ionic_adminq_post_wait_nomsg()` are the primary AdminQ command submission APIs.
- `ionic_adminq_service()` completes AdminQ descriptors by copying completions into `struct ionic_admin_ctx` and completing waiters.
- `ionic_notifyq_service()` processes NotifyQ events and schedules LIF deferred work for link changes and firmware resets.
- `ionic_adminq_poke_doorbell()` handles delayed AdminQ doorbell writes for the doorbell workaround path.
- `ionic_dev_cmd_wait()` and `ionic_dev_cmd_wait_nomsg()` wait on device-command register completion and handle firmware-down, timeout, and retry-on-`EAGAIN` cases.
- Top-level setup functions include `ionic_setup()`, `ionic_identify()`, `ionic_init()`, `ionic_reset()`, `ionic_port_identify()`, `ionic_port_init()`, and `ionic_port_reset()`.
- Module entry/exit are `ionic_init_module()` and `ionic_cleanup_module()`.

## Control Flow

AdminQ flow starts with a caller filling `struct ionic_admin_ctx`, posting it under `lif->adminq_lock`, checking queue space and firmware heartbeat, copying the command into the AdminQ descriptor, and ringing the queue. NAPI completion service walks completions, copies the firmware completion into the context, and completes the waiter. The wait path slices the total timeout, periodically checks firmware heartbeat/reset state, flushes the queue on timeout, and returns mapped errno.

NotifyQ flow reads event IDs monotonically, ignores old completions, and switches on event code. Link changes request link-status work. Reset events enqueue LIF reset work only when firmware status is available and a reset is not already in progress.

Device-command flow waits on MMIO done/status registers rather than AdminQ. It polls while firmware is up, retries `IONIC_RC_EAGAIN` within the maximum wait window, cleans command registers on completion, firmware-down, or timeout, and emits diagnostics when requested.

Top-level setup first initializes device register mappings via lower-level device setup, resets firmware state, identifies device and LIF capabilities, initializes the device, identifies/initializes the port, and tears port state down on reset/unload.

## Dependencies

The file depends on Linux module, printk, dynamic debug, netdevice, utsname, character classification, DMA through lower layers, and internal headers `ionic.h`, `ionic_bus.h`, `ionic_lif.h`, and `ionic_debugfs.h`. It depends on queue, CQ, heartbeat, bus, and dev-command helper implementations declared outside this file.

## Integration Points

- `ionic_lif.c` uses AdminQ post/wait APIs for queue, LIF attribute, RX mode, RX filter, RSS, VF, and timestamp commands.
- NotifyQ service directly triggers LIF link and firmware reset recovery paths through `ionic_link_status_check_request()` and `ionic_lif_deferred_enqueue()`.
- Probe/remove paths in bus code call the setup/identify/init/port functions declared here.
- Debugfs is created/destroyed at module load/unload around bus driver registration.

## Risks

- AdminQ flushing on timeout nulls contexts and advances tail indices; races with late completions must remain covered by `adminq_lock`.
- `__ionic_adminq_post_wait()` returns success when firmware is not running, which is intentional for teardown/recovery but surprising for new callers.
- Device-command retry logic only retries `EAGAIN` while enough time remains; changing timeout math can affect firmware update/control paths.
- NotifyQ reset handling relies on FW reset/stopping bits to avoid duplicate recovery jobs.
- Error translation collapses several firmware statuses to `-EIO`; diagnostics are important for root cause.

## Test/Build Signals

- Build should validate exported namespace symbols and module entry/exit wiring.
- Runtime signals include clean device identify, LIF identify, port identify/init, AdminQ command completions, NotifyQ link/reset events, and module unload cleanup.
- Negative tests should cover AdminQ full queue, firmware-down during wait, command timeout, `IONIC_RC_EAGAIN` retry, and reset event deduplication.
