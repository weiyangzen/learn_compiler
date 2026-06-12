# Research: sources/linux/drivers/firmware/ti_sci.c

## Purpose
This file implements the Linux driver for the Texas Instruments System Control Interface (TI SCI/TISCI). It provides the mailbox-backed transport, discovers firmware revision and capabilities, fills the public `struct ti_sci_handle` operation tables, exports handle/resource helper APIs to other kernel drivers, and integrates TI SCI firmware with reboot, power-off, and system suspend paths.

## Important APIs and Data Structures
- `struct ti_sci_xfer` represents one request/response transaction with a mailbox message, preallocated shared TX/RX buffer, expected RX length, and completion.
- `struct ti_sci_xfers_info` owns the transfer pool, sequence bitmap, semaphore limiting concurrent messages, and spinlock protecting allocation state.
- `struct ti_sci_desc` captures SoC integration parameters: default host ID, mailbox timeout, maximum pending messages, and maximum message size.
- `struct ti_sci_info` is the per-device driver state: device pointer, mailbox channels, transfer pool, debugfs state, public `ti_sci_handle`, host ID, firmware capability bits, global-list node, and user count.
- Public exported entry points include `ti_sci_get_handle()`, `ti_sci_put_handle()`, `devm_ti_sci_get_handle()`, `ti_sci_get_by_phandle()`, `devm_ti_sci_get_by_phandle()`, `ti_sci_get_free_resource()`, `ti_sci_release_resource()`, `ti_sci_get_num_resources()`, `devm_ti_sci_get_of_resource()`, and `devm_ti_sci_get_resource()`.
- `ti_sci_setup_ops()` wires internal command helpers into `core_ops`, `dev_ops`, `clk_ops`, `pm_ops`, resource-management ops, IRQ ops, ring/PSI-L/UDMAP ops, and processor ops inside the exported handle.

## Control Flow
Probe allocates `ti_sci_info`, selects the host ID from `ti,host-id` or the matched descriptor, preallocates all transfer buffers, sets up debugfs if available, initializes the mailbox client, requests `rx` and `tx` channels, and sends `TI_SCI_MSG_VERSION` to verify firmware communication. It then queries firmware capabilities, installs operation pointers, registers reboot and optional Partial-IO power-off handlers, logs ABI information, adds the instance to the global list, and populates child devices from the firmware node.

All command helpers follow a common pattern: allocate an indexed transfer with `ti_sci_get_one_xfer()`, fill a packed protocol request in `xfer_buf`, call `ti_sci_do_xfer()`, validate ACK/NACK flags in the response, copy returned fields to caller outputs, and release the transfer with `ti_sci_put_one_xfer()`. `ti_sci_rx_callback()` runs in mailbox RX context, uses the response header sequence number to find the outstanding transfer, validates message size, copies the response, and completes the waiter.

System suspend maps Linux suspend-to-memory to DM-managed low-power mode when firmware advertises it, optionally sends PM QoS latency constraints, enables IO isolation in noirq suspend, disables it in noirq resume, and reports wake reason when available. Reboot and sys-off paths send firmware reset or Partial-IO sleep requests and fall back to emergency restart when Partial-IO entry returns unexpectedly.

## Dependencies
- Mailbox framework and TI message manager payloads.
- Device tree / platform driver infrastructure, `of_platform_populate()`, and `device_get_match_data()`.
- Public protocol definitions from `<linux/soc/ti/ti_sci_protocol.h>` and private wire-format definitions from `ti_sci.h`.
- Debugfs, PM QoS, suspend, reboot/sys-off, bitmap, semaphore, spinlock, completion, and resource-management kernel helpers.

## Integration Points
- Client drivers obtain a `ti_sci_handle` by parent node or phandle and call operation-table methods instead of constructing mailbox messages directly.
- Clock, reset, power-domain, interrupt-router, DMA, remoteproc, and resource-management drivers depend on the device, clock, RM, IRQ, UDMAP, ring, PSI-L, and processor operation tables populated here.
- The driver is selected by OF compatibles `ti,k2g-sci` and `ti,am654-sci` with descriptor-specific timeouts/message sizes.
- Debug firmware logs can be exposed through debugfs when a `debug_messages` memory resource is present.

## Risks
- Correctness depends on firmware returning a valid sequence number; the callback indexes directly into the preallocated transfer block after only bitmap validation.
- All request and response sizes must stay within the SoC descriptor maximum message size; adding protocol structs can fail at runtime if descriptors are not updated.
- The handle user count is coarse and client-balanced manually for unmanaged gets; leaked or double-put handles only surface through warnings or stale counts.
- Suspend and sys-off paths execute firmware commands in sensitive phases, including noirq and shutdown contexts, so timeout and polling behavior must remain compatible with system state.
- Resource allocator math spans primary and secondary ranges; incorrect range counts or IDs can hand out invalid resource numbers.

## Test/Build Signals
- Build requires TI SCI protocol, mailbox, OF/platform, and the SoC-specific firmware driver configuration.
- Probe success is visible through the ABI log line and child device population under the TI SCI node.
- Runtime smoke tests include successful `ti_sci_get_handle()` from a child driver, device/clock ops returning ACK, and resource range allocation returning non-null IDs.
- Suspend/resume testing should check latency-constraint messages, IO isolation handling, wake-reason logging, and LPM abort behavior on firmware that advertises those capability bits.
