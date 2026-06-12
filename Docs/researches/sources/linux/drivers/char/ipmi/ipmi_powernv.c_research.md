# Research: sources/linux/drivers/char/ipmi/ipmi_powernv.c

## Purpose
This file implements the IPMI SMI transport for IBM PowerNV systems where firmware exposes IPMI operations through OPAL calls and an Open Firmware-described interrupt. It bridges the generic IPMI message handler to the OPAL send/receive ABI.

## Important APIs and Data Structures
- `struct ipmi_smi_powernv`: per-device transport context holding OPAL interface ID, registered `ipmi_smi` pointer, IRQ number, a spinlock, one outstanding `cur_msg`, and a reusable `struct opal_ipmi_msg` buffer.
- `ipmi_powernv_smi_handlers`: transport vtable passed into `ipmi_register_smi()`. It supplies `start_processing`, `sender`, `request_events`, `set_run_to_completion`, and `poll`.
- `ipmi_powernv_send()`: converts an `ipmi_smi_msg` into OPAL wire format and submits it through `opal_ipmi_send()`.
- `ipmi_powernv_recv()`: receives a completion with `opal_ipmi_recv()`, validates it, writes the response back into the current `ipmi_smi_msg`, and returns it to the core through `ipmi_smi_msg_received()`.
- `ipmi_opal_event()`: IRQ handler that drives receive processing.

## Control Flow
- Probe begins in `ipmi_powernv_probe()`. It validates the OF node, allocates transport state, reads `ibm,ipmi-interface-id` and interrupt information, maps or requests the IRQ, allocates the shared OPAL message buffer, and registers the transport with `ipmi_register_smi()`.
- `ipmi_powernv_start_processing()` is called by the IPMI core during registration and stores the `ipmi_smi` backpointer.
- When the core submits a message, `ipmi_powernv_send()` enforces one in-flight request, validates message length, copies netfn/cmd/payload into the OPAL structure, and calls `opal_ipmi_send()`. Success leaves the message parked in `cur_msg`.
- Completion is driven either by the IRQ path `ipmi_opal_event()` or polling path `ipmi_powernv_poll()`, both of which call `ipmi_powernv_recv()`.
- `ipmi_powernv_recv()` checks that a current message exists, calls `opal_ipmi_recv()`, treats `OPAL_EMPTY` as a benign poll miss, synthesizes an error reply for other failures, validates size and protocol version, copies the response into `msg->rsp`, clears `cur_msg`, and hands the message back upward.
- Remove path unregisters the SMI and frees IRQ/mapping resources.

## Dependencies
- IPMI core transport registration APIs from `<linux/ipmi_smi.h>`.
- Device tree and OF IRQ helpers from `<linux/of.h>` and `<linux/of_irq.h>`.
- PowerNV firmware interface from `<asm/opal.h>`, specifically `opal_ipmi_send()`, `opal_ipmi_recv()`, and `opal_event_request()`.

## Integration Points
- Registers as a platform driver matching OF compatible string `"ibm,opal-ipmi"`.
- Uses `ipmi_register_smi()`/`ipmi_unregister_smi()` to integrate with the generic message handler in `ipmi_msghandler.c`.
- Depends on OPAL firmware to serialize request/response semantics; the generic IPMI core sees it as a transport with poll support.

## Risks
- The transport assumes exactly one outstanding request. If upper layers or firmware semantics ever change, `cur_msg` becomes a throughput and correctness bottleneck.
- `request_events` and `set_run_to_completion` are stubs, so event-poll semantics rely entirely on the generic core’s periodic polling rather than transport-specific enablement.
- Unexpected OPAL reply sizes or versions are logged and dropped, which protects the core but can strand `cur_msg` state if firmware misbehaves in repeated ways.
- IRQ mapping fallback via `opal_event_request()` is platform-specific and failure-prone if DT interrupt metadata is incomplete.

## Test/Build Signals
- Build signals: `module_platform_driver(powernv_ipmi_driver)` and `MODULE_DEVICE_TABLE(of, ...)` show normal driver-model integration for OF-based PowerNV kernels.
- Runtime indicators include probe-time warnings for missing DT properties, IRQ request failures, and malformed OPAL responses.
- Useful tests would cover probe on valid/invalid DT nodes, send while busy returning `IPMI_NODE_BUSY_ERR`, poll-mode `OPAL_EMPTY`, IRQ completion delivery, and teardown after registration.
