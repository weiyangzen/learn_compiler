# Research: sources/linux/drivers/infiniband/hw/hfi1/intr.c

## Purpose

`intr.c` contains interrupt-adjacent helpers for link-up/link-down state changes and user receive/urgent interrupt wakeups. It moves link completion work out of hard interrupt context and bridges hardware events into port state, IB core events, PKEY updates, freeze handling, and user poll wakeups.

## Important APIs and Data Structures

- `handle_linkup_change()` is the exported link state transition handler for physical link notifications.
- `handle_user_interrupt()` wakes user contexts that armed receive or urgent polling.
- `struct hfi1_pportdata` fields updated here include `linkup`, neighbor GUID/type/port/security, `mgmt_allowed`, PKEY table entries, operational VLs, link widths, neighbor state, and status/error bits.
- `struct hfi1_ctxtdata` fields used by user interrupt handling include `in_use_ctxts`, `event_flags`, `wait`, and `urgent`.
- Internal helpers `set_mgmt_allowed()`, `add_full_mgmt_pkey()`, and `signal_ib_event()` encapsulate management permission, management PKEY insertion, and IB core event dispatch.

## Control Flow

When a link notification arrives, `handle_linkup_change()` first ignores no-op transitions. On link-up, quick-linkup/simulator mode performs VerifyCap-equivalent setup directly, then the function reads neighbor GUID, node type, port number, and FM security from CSRs, waits briefly for hardware settling, reads management permission, optionally adds the full management PKEY, marks the link up, clears offline reason, and updates active link widths.

On link-down, it marks the link down, clears operational VL details, resets link credits, starts freeze handling to clean egress, sets link-down user event bits, clears neighbor-normal state, and dispatches `IB_EVENT_PORT_ERR` if the IB device is registered.

`handle_user_interrupt()` takes `dd->uctxt_lock`, ignores contexts with no in-use subcontexts, then either clears `HFI1_CTXT_WAITING_RCV`, wakes waiters, and disables interrupt-available notification, or clears `HFI1_CTXT_WAITING_URG`, increments the urgent counter, and wakes waiters.

## Dependencies

This file depends on Linux PCI/delay/bitmap APIs, RDMA IB event dispatch, and local `hfi.h`, `common.h`, and `sdma.h`. It calls hardware CSR readers, 8051 config readers, link credit/freeze helpers, IB config/PKEY event helpers, and receive-control programming.

## Integration Points

- Link work items initialized in `init.c` call into link handlers that eventually use `handle_linkup_change()`.
- `file_ops.c` sets `HFI1_CTXT_WAITING_RCV` and `HFI1_CTXT_WAITING_URG` during `poll()`, then this file wakes those waiters.
- `hfi1_set_uevent_bits()` in `file_ops.c` is used here to notify user contexts of link-down events.
- IB core consumers receive port-error events through `ib_dispatch_event()` after successful driver registration.
- Management PKEY state is synchronized with hardware via `hfi1_set_ib_cfg()` and notified through `hfi1_event_pkey_change()`.

## Risks

- Link-up handling depends on timing: hardware needs `LINK_UP_DELAY` before management permission is trusted.
- Adding full management PKEY overwrites slot 2 after a warning if it contains an unexpected value; PKEY table ownership assumptions must remain valid.
- `signal_ib_event()` must only dispatch after `HFI1_INITTED` or it can notify the IB core before registration is complete.
- User interrupt handling races with close and context sharing, so it must hold `uctxt_lock` and verify `in_use_ctxts`.
- The receive interrupt branch disables interrupt-available notification after waking; missing this can cause interrupt storms, while premature disable can leave sleepers stuck.

## Test and Build Signals

- Build signals include successful resolution of link/freeze/PKEY/IB event helpers and `hfi1_ctxtdata` event flag constants.
- Runtime link-up logs should show neighbor GUID/type/port and correct management permission behavior.
- Link-down tests should observe user event bits, IB port error dispatch after registration, link credit reset, and freeze handling.
- Poll tests should confirm receive waiters and urgent waiters wake exactly when the corresponding interrupt path clears their waiting flags.
