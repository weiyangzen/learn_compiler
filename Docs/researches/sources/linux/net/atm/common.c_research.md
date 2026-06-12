# Research: sources/linux/net/atm/common.c

## Purpose
`common.c` implements the shared ATM virtual channel connection (VCC) socket core used by PVC and SVC protocol families. It owns VCC socket creation, teardown, connect, send, receive, polling, common socket options, ATM core initialization, and device-removal notification handling.

## Important APIs/Data Structures
The central objects are `struct atm_vcc`, its embedded `struct sock`, global `vcc_hash[VCC_HTABLE_SIZE]`, and `vcc_sklist_lock`. Public APIs include `vcc_create`, `vcc_release`, `vcc_connect`, `vcc_sendmsg`, `vcc_recvmsg`, `vcc_poll`, `vcc_setsockopt`, `vcc_getsockopt`, `vcc_process_recv_queue`, `atm_dev_release_vccs`, and ATM device notifier registration.

## Control Flow
`vcc_create` allocates a `VCC` proto socket and initializes ATM-specific fields. `vcc_connect` validates QoS and VPI/VCI choices, resolves or autoselects an ATM device, then `__vcc_connect` inserts the VCC into the hash, initializes the selected AAL transport, adjusts traffic parameters, and calls the device `open` hook. `vcc_sendmsg` enforces connection/readiness state, max SDU, send-buffer accounting, optional `pre_send`, and finally invokes the selected VCC/device send function. `vcc_recvmsg` dequeues datagrams and returns receive credit. Module init registers the common proto, PVC/SVC families, proc, and sysfs in order, with rollback on failure.

## Dependencies
This file depends on Linux socket core APIs, skbuff queues, ATM UAPI/device definitions, `resources.h` for device lookup/lists, `protocols.h` for AAL initialization, `signaling.h` for SVC QoS handoff, and proc/sysfs init functions declared in `common.h`.

## Integration Points
PVC and SVC socket operations call the common VCC APIs. ATM device drivers provide `struct atmdev_ops` hooks such as `open`, `close`, `send`, `send_bh`, `pre_send`, and `change_qos`. The notifier chain exposes physical signal changes to external ATM users, while `atm_dev_release_vccs` is called by resource deregistration.

## Risks
Correctness relies on careful pairing of socket refs, device refs, module refs, and hash-list lock coverage. VPI/VCI collision checks allow TX/RX sharing only in narrow cases, so regressions can break legacy ATM behavior. Send path failures must return TX accounting via `atm_return_tx`, and teardown must not race with device removal or signaling-daemon async release.

## Test/Build Signals
Build signals are successful compilation of `net/atm` with PVC and SVC enabled, no sparse/lockdep complaints around `vcc_sklist_lock`, and exported symbol resolution for ATM modules. Runtime signals include PVC/SVC socket creation, QoS setsockopt/connect success, send/receive accounting stability, `/proc/net/atm` visibility, and clean unload without rmem/wmem leakage diagnostics.
