# Research: sources/linux/drivers/gpu/drm/xe/xe_guc_relay.c

## Purpose
Implements SR-IOV VF/PF relay communication over GuC. It wraps inner VF/PF HXG messages in GuC relay transport actions, tracks request/response transactions, dispatches incoming actions to PF services or test handlers, and handles retry/busy/failure replies.

## Important APIs/Data Structures
- `xe_guc_relay_init()` initializes locks, work item, lists, diagnostics ratelimit, and mempool when SR-IOV is enabled.
- `xe_guc_relay_send_to_vf()` and `xe_guc_relay_send_to_pf()` send outbound relay messages and optionally wait for responses.
- `xe_guc_relay_process_guc2pf()` and `xe_guc_relay_process_guc2vf()` parse GuC relay events and pass inner messages to relay processing.
- Internal `struct relay_transaction` owns outer buffers, inner request/response pointers, RID, remote ID, completion, and list linkage.

## Control Flow
Outbound sends allocate a transaction from the mempool, generate a new RID, prepend PF-to-GuC or VF-to-GuC relay headers, and either send events directly or add requests to `pending_relays` and wait for completion. Replies from GuC are matched by remote ID and RID; success copies response data, busy waits again, retry resends, and failure converts firmware relay errors to errno. Incoming action messages allocate incoming transactions, queue them on `incoming_actions`, and schedule a worker. The worker invokes the test loop handler or PF service processing, sends success/failure/busy replies, and requeues actions that remain in progress.

## Dependencies
Depends on GuC SR-IOV and relay ABI headers, GuC CT blocking send, HXG helpers, Xe SR-IOV mode helpers, PF service request processing, workqueues, mempool, completions, spinlocks, ratelimited diagnostics, KUnit static stubs, and fault injection.

## Integration Points
GuC CT dispatch calls process functions for GuC-to-PF/VF relay events. SR-IOV PF services receive VF requests through `xe_gt_sriov_pf_service_process_request()`. VF code can send requests to PF through `xe_guc_relay_send_to_pf()`, and PF code can send to VFs when `CONFIG_PCI_IOV` is enabled.

## Risks
Transaction matching depends on RID uniqueness and remote ID correctness. Incoming requests arrive with CTB lock constraints, so mempool allocation and deferred worker processing are essential. Timeout/retry/busy handling can reenter send/wait loops. Error sanitization differs between debug and non-debug builds to avoid leaking details to remote functions.

## Test/Build Signals
Includes `tests/xe_guc_relay_test.c` under Xe KUnit. `ALLOW_ERROR_INJECTION(xe_guc_relay_init, ERRNO)` supports init failure tests. Runtime validation includes SR-IOV PF/VF relay traffic, timeout paths, busy/retry handling, and PF service request processing.
