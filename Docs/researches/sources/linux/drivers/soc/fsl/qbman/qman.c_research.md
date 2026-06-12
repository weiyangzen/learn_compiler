# Research: sources/linux/drivers/soc/fsl/qbman/qman.c

## Purpose
This file implements the core DPAA QMan software portal and frame queue API. It owns low-level portal ring access for enqueue commands, dequeue responses, message-ring events, and management commands, then exposes higher-level operations for creating, initializing, scheduling, retiring, querying, dequeuing, enqueuing, and destroying QMan frame queues and congestion groups.

## Important APIs/Data Structures
Key portal-side ring structures include `struct qm_eqcr`, `struct qm_dqrr`, `struct qm_mr`, `struct qm_mc`, and the low-level `struct qm_portal`. The driver-level `struct qman_portal` wraps the low-level portal with CPU affinity, IRQ masks, SDQCR state, work items, congestion callback lists, and the active VDQCR owner. Public APIs include `qman_create_affine_portal()`, `qman_create_fq()`, `qman_init_fq()`, `qman_schedule_fq()`, `qman_retire_fq()`, `qman_oos_fq()`, `qman_volatile_dequeue()`, `qman_enqueue()`, `qman_create_cgr()`, `qman_delete_cgr_safe()`, resource allocators, and release helpers.

## Control Flow
Portal creation maps the supplied CE/CI addresses into the low-level portal, initializes EQCR/DQRR/MR/MC, configures interrupt thresholds, allocates congestion state snapshots, requests the IRQ, checks for dirty rings, and programs an initial SDQCR. Fast polling drains DQRR entries and invokes FQ dequeue callbacks. Slow polling disables slow interrupt sources and schedules workqueue handlers for congestion and message-ring processing. FQ state transitions are driven by management command responses plus message-ring FQRN/FQRL/FQPN events.

## Dependencies
The file depends on `qman_priv.h` for private structures, management command layouts, pool masks, and prototypes. It uses QMan public definitions from included private headers, Linux per-CPU state, genalloc, workqueues, IRQ APIs, wait queues, DMA mapping, and platform device linkage. It also depends on global setup from `qman_ccsr.c`, especially `qman_ip_rev`, gen_pools, and pool-channel masks.

## Integration Points
`qman_portal.c` calls `qman_create_affine_portal()` and uses `qman_shutdown_fq()` during kexec cleanup. Device drivers consume the exported FQ, CGR, portal polling, and resource allocation APIs. `qman_test_api.c` and `qman_test_stash.c` exercise the FQ lifecycle, enqueue/dequeue paths, retirement, stashing, and dynamic FQID allocation.

## Risks
The code is highly stateful and timing-sensitive: portal ring valid-bit handling, raw register access, preemption control, IRQ source masking, and message-ring draining must remain ordered. Several paths rely on assertions or caller preconditions, such as destroying only quiesced FQs. `qman_enqueue()` does not propagate ring-full failure as an error, so callers may not see backpressure directly. Cleanup scans and shutdown loops can be expensive across large FQID ranges.

## Test/Build Signals
Successful build requires the DPAA/QBMan public headers and the QMan CCSR/portal files. Runtime signals include portal initialization logs, absence of `MCR timeout`, `MR dirty`, `EQCR unclean`, and QMan error IRQ messages. The local tests in `qman_test_api.c` and `qman_test_stash.c` provide targeted exercise of frame queue lifecycle and portal dequeue behavior.
