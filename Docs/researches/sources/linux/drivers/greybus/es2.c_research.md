# Research: sources/linux/drivers/greybus/es2.c

## Purpose

This file implements the Greybus AP USB transport for ES2 controller chips. It binds a USB device, creates a Greybus host device, moves Greybus operation messages over bulk USB endpoints, manages CPort control through vendor requests and ARPC, and exposes optional APB logging through debugfs.

## Important APIs/Data Structures

- `struct es2_ap_dev` is the per-USB-interface state: USB device/interface, Greybus host device, CPort IN/OUT URB pools, APB log FIFO/task, ARPC endpoint, ARPC list, and locks.
- `struct es2_cport_in` stores the CPort bulk-IN endpoint, URBs, and buffers.
- `struct arpc` tracks one APBridgeA RPC request, response, completion, and active-list membership.
- `es2_driver` is the `struct gb_hd_driver` callback table used by the Greybus host layer.
- `es2_ap_driver` is the USB driver matching device `18d1:1eaf`.

## Control Flow

`ap_probe()` queries the controller CPort count, creates a `gb_host_device`, reserves fixed CDSI CPorts, discovers bulk endpoints, allocates CPort and ARPC URBs, creates debugfs log controls, enables ARPC RX, adds the Greybus host, and finally enables CPort RX URBs.

Outgoing Greybus messages enter `message_send()`. The transport validates the CPort, obtains a pooled or dynamic OUT URB, stores the CPort in the Greybus header pad byte, submits a bulk OUT URB, and later reports completion through `greybus_message_sent()` from `cport_out_callback()`. Cancellation kills the associated URB while guarding pooled URB reuse.

Incoming CPort bulk data reaches `cport_in_callback()`, which validates URB status and message length, unpacks the CPort from the header pad byte, and calls `greybus_data_rcvd()` for the core operation layer.

CPort lifecycle callbacks use USB vendor requests or `arpc_sync()` to set flags, mark connected, flush, shutdown, quiesce, clear, and control latency tags. `ap_disconnect()` removes the host, disables IN URBs, disables ARPC RX, and destroys USB/debugfs resources.

## Dependencies

The file depends on USB core APIs, URBs, kfifo, kthreads, debugfs, spinlocks, Greybus host/operation APIs, `arpc.h`, and tracepoints from `greybus_trace.h`. It relies on `<linux/greybus.h>` for CPort IDs, message headers, host-device APIs, and APB vendor request constants.

## Integration Points

The Greybus core sees this file only through `gb_hd_create()`, `gb_hd_add()`, `greybus_data_rcvd()`, and `greybus_message_sent()`. The SVC and protocol stack use the host callbacks indirectly. Debugfs integration provides `apb_log_enable` and `apb_log` under the shared Greybus debugfs root.

## Risks

The transport stores the CPort in a header pad byte, so any change to Greybus message header semantics can break ES2 framing. URB cancellation has delicate lifetime rules around `message->hcpriv`, `usb_get_urb()`, and preallocated URB busy/cancelled flags. Error paths in `ap_probe()` funnel through `es2_destroy()`, so partially initialized state must remain safe to destroy. ARPC completion races are managed with a spinlock and active flag; missed responses become timeouts or invalid response logs.

## Test/Build Signals

Build signals include successful USB-driver registration, the `arpc.h` request definitions resolving, and `struct gb_hd_driver` callback compatibility. Runtime signals include probe on `18d1:1eaf`, creation of `greybusN`, SVC handshake over CPort traffic, successful `gb_message_submit` tracepoints, resubmitted IN URBs, and functioning APB log debugfs reads. Disconnect tests should show `gb_hd_del()` followed by URB teardown without use-after-free warnings.
