# Research: sources/linux/drivers/gpu/drm/i915/gt/intel_execlists_submission.c

## Purpose
`intel_execlists_submission.c` implements the legacy logical-ring/execlists submission backend for i915 engines. It queues requests, selects work by priority, writes execlist descriptors to hardware, processes context status buffer events, handles timeslicing and preemption, supports virtual engines for load balancing, and provides reset and debug dump support.

## Important APIs/data structures
The exported APIs are `intel_execlists_submission_setup()`, `intel_execlists_show_requests()`, and `intel_execlists_dump_active_requests()`. The file defines CSB status bit masks, ELSP status bits, `EXECLISTS_REQUEST_SIZE`, and `struct virtual_engine`, which embeds an `intel_engine_cs`, an `intel_context`, per-sibling rb nodes, a single pending request, and sibling engine pointers. It uses `engine->execlists.pending`, `inflight`, `active`, timers, CSB pointers, and `sched_engine` priority queues.

## Control flow
Requests enter through `execlists_submit_request()`, which locks the scheduler engine, handles hold-list ancestry, queues by priority, updates the priority hint, and kicks the tasklet when needed. The high-priority tasklet `execlists_submission_tasklet()` reads CSB events through `process_csb()`, handles preemption timeout/error state, dequeues more work with `execlists_dequeue_irq()`, starts timeslices, and post-processes completed requests. `execlists_dequeue()` merges consecutive compatible requests from the same context, considers virtual-engine rb queues, checks preemption and timeslice expiry, updates context descriptors, and submits ports. Reset flow prepares/cancels/rewinds active and pending requests, resets CSB pointers, and resumes submission. Virtual engine flow queues one request onto each eligible physical sibling tree; the first sibling to consume it transfers the context and submits it physically.

## Dependencies
This file depends on logical ring context helpers, scheduler engine primitives, request and timeline code, GT PM, breadcrumbs, reset, engine heartbeat, workarounds, MOCS, uncore MMIO helpers, timers, tasklets, DRM printers, and i915 trace/debug macros.

## Integration points
It installs engine callbacks for request allocation, submission, active tracking, busyness, IRQ handling, reset, PM park/release, and context ops. It integrates with GuC-independent engine scheduling, priority inheritance, engine reset handling, virtual engine creation through context ops, user-visible request diagnostics, and selftests.

## Risks
The code runs across IRQ, tasklet, timer, RCU, and scheduler-lock contexts, so ordering bugs can become missed completions, double submissions, or stale virtual-engine nodes. Preemption and timeslice paths intentionally unwind inflight requests while hardware may still complete them. CSB parsing is platform-specific and invalid events trigger engine reset. Virtual engines are tightly coupled to this backend and reject non-execlists siblings.

## Test/build signals
Build coverage validates callback signatures and platform macro availability. Runtime signals include execlists selftests, request completion under priority changes, forced preemption and timeout behavior, engine reset recovery, virtual engine load balancing, scheduler debug dumps, and clean suspend/resume after tasklet/timer setup.
