# Research: sources/linux/drivers/gpu/drm/xe/xe_execlist.c

## Purpose
`xe_execlist.c` implements the execlist submission backend used when GuC submission is disabled. It creates per-engine execlist ports, integrates with DRM scheduler, and starts LRC descriptors through MMIO.

## Important APIs/data structures
Public APIs are `xe_execlist_init()`, `xe_execlist_port_create()`, and `xe_execlist_port_destroy()`. Backend ops are provided through a static `xe_exec_queue_ops` table. Important internal helpers start LRCs, idle ports, choose active queues by priority, handle IRQ/poll fallback, run/free scheduler jobs, and destroy queues asynchronously.

## Control flow
Port creation allocates a kernel LRC, initializes priority lists and lock state, installs an IRQ handler on the hardware engine, and starts a one-second timer used as an interrupt-failure fallback. Queue init asserts GuC submission is disabled, initializes a DRM scheduler/entity, connects the queue to the port, and assigns a name. Running a job emits commands through `ring_ops->emit_job()` and marks the execlist queue active. The active-selection path walks priorities from high to low, skips idle queues, and writes the selected LRC descriptor to execlist registers. Destruction queues async work to remove active-list membership and call `xe_exec_queue_fini()`.

## Dependencies
The file depends on DRM managed allocation and scheduler APIs, Xe MI instructions, engine/GT/LRC registers, BO/device/queue/IRQ/LRC/MMIO/MOCS/ring/sched-job helpers.

## Integration points
`xe_exec_queue_create()` calls the backend `init()` selected by `gt->exec_queue_ops`. Hardware engines call the installed IRQ handler. DRM scheduler calls `run_job` and `free_job`.

## Risks
Many backend operations are marked `NIY`, including kill, priority changes, suspend/resume, reset status, and active checks. The timer comments acknowledge interrupt races. MMIO start requires context-image write ordering and correct force of legacy mode/MSI-X bits.

## Test/build signals
Runtime signals include log output enabling execlist submission, scheduled job execution through DRM scheduler, timer-driven progress when IRQs fail, and absence of GuC submission. Build signals include backend ops compatibility with `struct xe_exec_queue_ops`.
