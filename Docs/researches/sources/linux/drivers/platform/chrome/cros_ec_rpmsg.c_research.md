# Research: sources/linux/drivers/platform/chrome/cros_ec_rpmsg.c

## Purpose

This file implements the ChromeOS EC transport over rpmsg. It registers an rpmsg driver, wraps protocol v3 packet transfers in rpmsg sends and completion waits, handles asynchronous EC host-event messages, and connects the transport to the common Chrome EC core registration path.

## Important APIs/Data Structures

- `struct cros_ec_rpmsg_response` is the wire wrapper for rpmsg messages from the EC, with `type` distinguishing command replies from host events.
- `struct cros_ec_rpmsg` stores the rpmsg device, endpoint, transfer completion, host-event work item, pending-event flag, and probe completion flag.
- `cros_ec_pkt_xfer_rpmsg()` is the packet transport callback assigned to `ec_dev->pkt_xfer`.
- `cros_ec_rpmsg_callback()` demultiplexes incoming rpmsg data and either completes the pending transfer or schedules host-event processing.
- `cros_ec_rpmsg_probe()` allocates `struct cros_ec_device`, creates the endpoint, and calls `cros_ec_register()`.

## Control Flow

- Probe allocates the EC core object and rpmsg private state, assigns `cmd_xfer` to an unsupported legacy stub and `pkt_xfer` to the rpmsg packet implementation, then creates a custom endpoint.
- For a command, `cros_ec_pkt_xfer_rpmsg()` calls `cros_ec_prepare_tx()`, sends `ec_dev->dout` through `rpmsg_send()`, waits up to `EC_MSG_TIMEOUT_MS` for `xfer_ack`, validates result, length, and checksum, copies payload into `ec_msg->data`, and delays after reboot commands.
- Incoming rpmsg callbacks subtract the response wrapper header. Host command replies are copied into `ec_dev->din` and complete the waiter; host-event markers schedule `cros_ec_irq_thread()` through work after probe is complete or mark a pending event during probe.
- Remove unregisters the EC core, destroys the endpoint, and cancels host-event work.
- Suspend/resume delegate to `cros_ec_suspend()` and `cros_ec_resume()`.

## Dependencies

- rpmsg core APIs: `rpmsg_send()`, endpoint creation/destruction, and `struct rpmsg_driver`.
- Common Chrome EC core helpers from `cros_ec.h` and protocol helpers from platform headers.
- Kernel completion and workqueue primitives.
- Device tree match data for `google,cros-ec-rpmsg`.

## Integration Points

- The common EC core calls this file's xfer callbacks after `cros_ec_register()`.
- EC host events integrate with the standard EC interrupt thread through `cros_ec_irq_thread()`.
- The rpmsg endpoint callback is the only receive path for both synchronous command replies and asynchronous events.

## Risks

- The transport only supports packet protocol; legacy command transfer always returns `-EINVAL`.
- A single completion and shared `ec_dev->din` assume the EC core serializes command transfers.
- Host events arriving before registration are queued only as a boolean, so multiple early events collapse into one scheduled processing pass.
- Length truncation protects the input buffer but may hide malformed EC/rpmsg peer behavior.
- Command timeout maps to `-EIO`, so callers may not distinguish transport silence from other I/O failures.

## Test/Build Signals

- Build signal is successful registration through `module_rpmsg_driver()` with OF match `google,cros-ec-rpmsg`.
- Runtime debug/error logs report send failures, timeouts, invalid types, checksum errors, and overlength replies.
- Protocol-layer tracepoints from `cros_ec_proto.c` cover commands sent over this transport.
