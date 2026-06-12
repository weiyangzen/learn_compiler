# Research: sources/linux/drivers/hid/bpf/progs/hid_bpf_async.h

## Purpose

This header provides a small framework for delayed or asynchronous HID-BPF work using BPF timers, BPF workqueues, and an array map of reusable async contexts. It lets HID-BPF programs schedule callbacks that later allocate a HID context by ID and run outside the original event path.

## Important APIs/Data Structures

- `HID_BPF_ASYNC_MAX_CTX` must be defined before including this header and controls the map size.
- `enum hid_bpf_async_state` tracks context lifecycle: unset, initializing, initialized, starting, and running.
- `struct hid_bpf_async_map_elem` stores a spin lock, state, `bpf_timer`, `bpf_wq`, and HID ID.
- `hid_bpf_async_ctx_map` is a `BPF_MAP_TYPE_ARRAY` containing async state entries.
- `HID_BPF_ASYNC_CB(cb)` wraps a workqueue callback so it allocates/releases `struct hid_bpf_ctx`.
- `HID_BPF_ASYNC_FUN(fun)`, `HID_BPF_ASYNC_INIT(fun)`, and `HID_BPF_ASYNC_DELAYED_CALL(fun, ctx, delay)` are the public macro API for declaring, initializing, and scheduling async functions.
- `hid_bpf_async_delayed_call()` schedules immediate workqueue execution or timer-delayed workqueue startup.

## Control Flow

Initialization calls `hid_bpf_async_get_ctx()`, which finds an unset map slot, initializes its timer and workqueue, assigns the timer callback, and marks it initialized.

Scheduling calls `hid_bpf_async_delayed_call()`. It looks up the selected map entry, validates state under the spin-lock guard, marks it starting, records the HID device ID, installs the workqueue callback, and either starts a timer or starts the workqueue immediately.

When a timer expires, `__start_wq_timer_cb()` starts the workqueue. When the workqueue runs, the `HID_BPF_ASYNC_CB` wrapper allocates a HID context for the saved HID ID, marks the entry running, calls the user function, marks it initialized again, and releases the context.

## Dependencies

The header depends on HID-BPF helper kfuncs from `hid_bpf_helpers.h`, BPF timer/workqueue kfuncs, `guard(bpf_spin)` cleanup locking, `bpf_for`, and kernel BPF map/timer/workqueue types from `vmlinux.h`. It defines `CLOCK_MONOTONIC` locally for timer initialization.

## Integration Points

HID-BPF programs include this header when they need delayed output requests, follow-up input reports, or retry work outside the original callback. The async map lives in the BPF object and the callbacks integrate with kernel BPF timer and workqueue infrastructure.

## Risks

The include-time `#error` prevents accidental use without a bounded context count. State transitions must stay verifier-safe and race-safe; incorrect state handling can reject valid calls or allow conflicting work. Callback wrappers depend on successful `hid_bpf_allocate_context()`, and failures silently return zero. The async slot is reserved permanently after initialization; there is no path in this header to return a slot to `UNSET`.

## Test/Build Signals

Build validation should include a program defining `HID_BPF_ASYNC_MAX_CTX` and using the macros, ensuring timer/workqueue kfuncs are available in the target kernel. Runtime validation should check immediate and delayed scheduling, callback execution, state return to initialized, proper behavior when context allocation fails, and rejection when scheduling an uninitialized or starting slot.
