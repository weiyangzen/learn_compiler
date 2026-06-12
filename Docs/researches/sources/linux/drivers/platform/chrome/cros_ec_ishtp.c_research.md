# Research: sources/linux/drivers/platform/chrome/cros_ec_ishtp.c

## Purpose
This file implements the ChromeOS EC transport over Intel ISH Transport Protocol. It lets the shared Chrome EC core communicate with EC firmware running on the Integrated Sensor Hub.

## Important APIs/Data Structures
`struct header` prefixes ISHTP messages with channel, status, token, and reserved bytes. `struct cros_ish_out_msg` and `struct cros_ish_in_msg` wrap Chrome EC protocol v3 request/response structs. `struct response_info` tracks the pending response buffer, expected token, status, and waitqueue. `struct ishtp_cl_data` is per-client transport state. A global `init_lock` rwsem blocks traffic during init/reset.

## Control Flow
Probe allocates an ISHTP client, connects to the firmware GUID, registers the event callback, then creates and registers a `cros_ec_device` with only `pkt_xfer`. `cros_ec_pkt_xfer_ish()` prepares a protocol v3 request, sends it through `ish_send()`, waits for a token-matched response, validates checksum/data length, and returns payload length. Incoming packets are parsed in `process_recv()`: command responses wake the waiter, MKBP events schedule work that calls `cros_ec_irq_thread()`. Reset work tears down and reconnects the ISHTP client under the write lock.

## Dependencies
The driver depends on `intel-ish-client-if`, Chrome EC core/protocol helpers, PCI/module infrastructure, waitqueues, workqueues, and PM sleep operations.

## Integration Points
It binds to an ISHTP firmware GUID and registers a Chrome EC core device. MKBP event packets feed into the shared event notifier chain via `cros_ec_irq_thread()`.

## Risks
Only one global `init_lock` protects all instances, so multiple devices would serialize resets and transfers. `wait_event_interruptible_timeout()` return value is not used to distinguish interruption from timeout; the code only checks whether `received` became true. Token state is static in `ish_send()`, shared across instances.

## Test/Build Signals
Build is controlled by `CONFIG_CROS_EC_ISHTP` and `INTEL_ISH_HID`. Runtime tests should cover host command transfer, token mismatch dropping, MKBP event delivery, reset recovery, removal cleanup, and suspend/resume delegation to the EC core.
