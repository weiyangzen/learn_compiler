# Research: sources/linux/arch/powerpc/sysdev/xive/xive-internal.h

## Purpose
This header defines the internal contract shared by the generic XIVE core and its backend implementations. It centralizes per-CPU state, the backend operation table, a queue allocation helper, and exported init/debug declarations that are not part of the public architecture header.

## Important APIs/data structures
- Constants:
  - `XIVE_BAD_IRQ`: sentinel logical IRQ used when a source should never fire.
  - `XIVE_MAX_IRQ`
  - `XIVE_MAX_QUEUES`
- `struct xive_cpu`:
  - optional SMP IPI fields `hw_ipi` and `ipi_data`
  - `chip_id`
  - `queue[XIVE_MAX_QUEUES]`
  - `pending_prio`
  - cached `cppr`
- `struct xive_ops` callback table:
  - source lifecycle: `populate_irq_data`, `configure_irq`, `get_irq_config`
  - queue lifecycle: `setup_queue`, `cleanup_queue`
  - CPU lifecycle: `prepare_cpu`, `setup_cpu`, `teardown_cpu`
  - backend matching and shutdown
  - interrupt-flow helpers: `update_pending`, `sync_source`, optional `esb_rw`
  - SMP hooks: `get_ipi`, `put_ipi`
  - debug hooks: `debug_show`, `debug_create`
  - `name`
- Declared helpers:
  - `xive_core_init()`
  - `xive_queue_page_alloc()`
  - `xive_core_debug_init()`
  - `xive_alloc_order()`
- External flags:
  - `xive_cmdline_disabled`
  - `xive_has_save_restore`

## Control flow
- There is no executable logic beyond `xive_alloc_order()`, which converts a queue shift into a page-allocation order used by both backends and teardown paths.
- In practice, this header governs control flow indirectly by defining the callbacks the generic core will invoke at each initialization, IRQ handling, CPU bringup, and teardown stage.

## Dependencies
- Depends on externally declared `struct xive_irq_data`, `struct xive_q`, and `struct device_node` from architecture and Linux headers already included by source files.
- Used by `common.c`, `native.c`, and `spapr.c`.

## Integration points
- Backend files instantiate `struct xive_ops` against this contract.
- `common.c` stores a pointer to one `xive_ops` instance and drives the backend exclusively through this interface.
- Queue allocation order helper is shared anywhere queue pages are allocated/freed or shared with firmware/ultravisor.

## Risks
- This file is small but high leverage: any callback signature change forces synchronized edits across all backends and the core.
- `XIVE_BAD_IRQ` semantics are relied upon by startup/shutdown and queue flushing; changing it would affect safety checks across the subsystem.
- `XIVE_MAX_QUEUES` is currently 8 even though the core uses one queue today; future multi-priority work depends on consistent interpretation.

## Test/build signals
- Build signal is compile-time coherence: all XIVE sources must agree on the callback signatures and structure layouts.
- Runtime signal is indirect: incorrect definitions here would break backend registration, IRQ routing, or CPU setup very early.
