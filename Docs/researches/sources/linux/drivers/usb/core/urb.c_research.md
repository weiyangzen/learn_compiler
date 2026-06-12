# Research: sources/linux/drivers/usb/core/urb.c

## Purpose
`urb.c` implements core URB lifetime, anchoring, validation, submission, cancellation, poisoning, and anchor bulk operations. It is the central asynchronous transfer API layer between USB device drivers and host controller drivers.

## Important APIs/Data Structures
- Lifetime APIs: `usb_init_urb()`, `usb_alloc_urb()`, `usb_free_urb()`, and `usb_get_urb()`.
- Anchor APIs: `usb_anchor_urb()`, `usb_unanchor_urb()`, `usb_kill_anchored_urbs()`, `usb_poison_anchored_urbs()`, `usb_unpoison_anchored_urbs()`, `usb_wait_anchor_empty_timeout()`, `usb_get_from_anchor()`, `usb_scuttle_anchored_urbs()`, and `usb_anchor_empty()`.
- Validation/submission APIs: `usb_pipe_type_check()`, `usb_urb_ep_type_check()`, and `usb_submit_urb()`.
- Cancellation APIs: `usb_unlink_urb()`, `usb_kill_urb()`, `usb_poison_urb()`, `usb_unpoison_urb()`, and `usb_block_urb()`.
- `urb->reject`, `urb->use_count`, `urb->anchor`, `urb->ep`, `urb->transfer_flags`, and `urb->iso_frame_desc[]` are key state fields.

## Control Flow
URBs are initialized with krefs and list heads. Submission rejects malformed or already-active URBs, resolves the endpoint from the pipe, checks device state, validates control setup direction and length, sets direction flags, runs KMSAN handling, validates max packet and isochronous packet sizes, checks scatter-gather alignment, filters transfer flags, normalizes periodic intervals, and finally calls `usb_hcd_submit_urb()`.

Cancellation has three levels. `usb_unlink_urb()` requests asynchronous cancellation through the HCD. `usb_kill_urb()` increments `reject`, unlinks with `-ENOENT`, and waits for `use_count` to drain before allowing reuse. `usb_poison_urb()` also increments `reject` but does not decrement it until `usb_unpoison_urb()`, preventing future submissions. Anchor helpers use the same primitives across all URBs linked to an anchor, with wakeup suppression available while completions are running.

## Dependencies
- USB/HCD interfaces from `linux/usb.h` and `linux/usb/hcd.h`.
- Kernel primitives: krefs, lists, atomics, spinlocks, wait queues, memory barriers, scatterlists, `ilog2()`, and KMSAN hooks.
- HCD callbacks: `usb_hcd_submit_urb()` and `usb_hcd_unlink_urb()`.

## Integration Points
- All USB class and function drivers submit asynchronous transfers through this API.
- Synchronous helpers in `message.c` allocate URBs and ultimately call `usb_submit_urb()`.
- HCD giveback paths cooperate with anchors, `use_count`, `reject`, and wakeup suppression.

## Risks
- Incorrect URB initialization can cause rejected submissions, HCD warnings, or undefined completion behavior.
- Drivers must not free URBs while unlink/kill/completion paths can still reference them.
- `usb_unlink_urb()` completion can happen during the call, so callers must not hold locks also taken by completion handlers.
- Poisoning increments `reject` persistently; missing `usb_unpoison_urb()` prevents later reuse.
- Isochronous and periodic interval validation is speed-specific; invalid packet lengths or intervals fail before HCD submission.

## Test/Build Signals
- Exercise control, bulk, interrupt, and isochronous submissions with valid and invalid parameters.
- Validate anchor behavior during disconnect, timeout, poison/unpoison, and completion races.
- Lockdep and KASAN/KMSAN are useful around completion-time freeing, anchor unlinks, and transfer-buffer ownership via `URB_FREE_BUFFER`.
