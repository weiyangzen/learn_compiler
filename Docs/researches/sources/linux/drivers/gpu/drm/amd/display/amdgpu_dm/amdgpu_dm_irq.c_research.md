# Research: sources/linux/drivers/gpu/drm/amd/display/amdgpu_dm/amdgpu_dm_irq.c

## Purpose

`amdgpu_dm_irq.c` implements Display Manager's interrupt-dispatch layer on top of the base AMDGPU IRQ framework. It maintains separate high-context and low-context handler tables for DC IRQ sources, maps base-driver interrupt vectors back to DC IRQ sources, dispatches high-context handlers immediately, schedules low-context handlers on workqueues, and wires DM-specific set/process hooks into AMDGPU IRQ sources for vblank, pageflip, HPD, HPDRX, vupdate, vline0, and DMUB outbox/trace events.

## Important APIs/Data Structures

- `struct amdgpu_dm_irq_handler_data` stores a list node, handler function, argument, DM pointer, DC IRQ source, and work item.
- Handler table locking uses `adev->dm.irq_handler_list_table_lock` through `DM_IRQ_TABLE_LOCK()`/`DM_IRQ_TABLE_UNLOCK()`.
- Public functions:
  - `amdgpu_dm_irq_init()`
  - `amdgpu_dm_irq_fini()`
  - `amdgpu_dm_irq_register_interrupt()`
  - `amdgpu_dm_irq_unregister_interrupt()`
  - `amdgpu_dm_irq_suspend()`
  - `amdgpu_dm_irq_resume_early()`
  - `amdgpu_dm_irq_resume_late()`
  - `amdgpu_dm_set_irq_funcs()`
  - `amdgpu_dm_outbox_init()`
  - `amdgpu_dm_hpd_init()`
  - `amdgpu_dm_hpd_fini()`
- Static dispatch helpers:
  - `amdgpu_dm_irq_handler()`
  - `amdgpu_dm_irq_immediate_work()`
  - `amdgpu_dm_irq_schedule_work()`
  - `dm_irq_work_func()`

## Control Flow

`amdgpu_dm_irq_init()` initializes the spinlock and all list heads for each `DAL_IRQ_SOURCES_NUMBER` source in both high and low context tables.

`amdgpu_dm_irq_register_interrupt()` validates a DC IRQ source/context pair, allocates handler data, initializes work for low-context registrations, and appends the handler to the selected list. `amdgpu_dm_irq_unregister_interrupt()` searches both interrupt contexts for a handler and removes/frees it.

When the base AMDGPU IRQ framework invokes DM's `.process` hook, `amdgpu_dm_irq_handler()` translates IV data into a `dc_irq_source`, acknowledges it through DC, calls all high-context handlers while holding the table lock, and schedules low-context handlers.

`amdgpu_dm_irq_schedule_work()` tries to queue an existing low-context work item on `system_highpri_wq`. If all existing work items are already queued, it allocates a duplicate handler data entry in atomic context and queues that, preserving handling of repeated interrupts.

Suspend/resume flows disable and re-enable HPD/HPDRX DC interrupts and flush low-context HPD work. Late resume re-enables HPD, early resume re-enables HPDRX, and DRM polling is disabled/enabled around suspend when active.

HPD initialization clears all HPD sources, iterates DRM connectors, enables base-driver HPD IRQ refs or direct DC interrupts, enables HPDRX directly, and initializes polling for analog connectors. HPD teardown reverses those references and direct interrupt enables.

## Dependencies

This file depends on AMDGPU IRQ framework types (`amdgpu_irq_src`, `amdgpu_iv_entry`, `amdgpu_irq_src_funcs`, `amdgpu_irq_get/put`), DRM connector iteration and polling helpers, AMD DC interrupt APIs (`dc_interrupt_set`, `dc_interrupt_ack`, `dc_interrupt_to_irq_source`), and AMDGPU DM connector/link state.

## Integration Points

- `amdgpu_dm_set_irq_funcs()` installs DM `.set` and `.process` functions into AMDGPU IRQ sources.
- DC components register/unregister handlers through `amdgpu_dm_irq_register_interrupt()` and `amdgpu_dm_irq_unregister_interrupt()`.
- Base AMDGPU IRQ delivery enters DM through `amdgpu_dm_irq_handler()`.
- HPD connector setup/teardown integrates with DRM connector lists and AMDGPU IRQ reference counting.
- Idle optimization is affected by `dm_irq_state()`, which disables idle optimizations before enabling or disabling some CRTC-related interrupts when IPS support is active.

## Risks

- `remove_irq_handler()` compares the unregister argument to `handler->handler`, while the public API documentation says the returned handler index is passed back. This is a sensitive contract area.
- `amdgpu_dm_irq_schedule_work()` can allocate duplicate handler entries from interrupt context; cleanup relies on later unregister/fini paths.
- High-context handlers run under the IRQ table spinlock and must not sleep.
- Suspend and fini paths release the table lock before flushing work based on list pointers; concurrent registration/unregistration must remain controlled by higher-level lifecycle rules.
- HPD init has a documented mismatch between BIOS-reported HPD sources and `mode_info.num_hpd`, requiring a fallback direct `dc_interrupt_set()` path.

## Test/Build Signals

- Build should validate all AMDGPU IRQ source hooks and DC IRQ source constants.
- Runtime tests should cover HPD plug/unplug, HPDRX short pulses, vblank, pageflip, vupdate/vline0, and DMUB outbox interrupts.
- Suspend/resume testing should confirm HPD/HPDRX re-enable order and no stale work items after resume.
- Stress testing repeated low-context interrupts can exercise the duplicate work allocation path.
