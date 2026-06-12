# Research: sources/linux/include/trace/events/dlm.h

## Purpose
This header defines the `dlm` trace system for the Distributed Lock Manager. It traces lock requests and completions, AST/BAST callbacks, unlocks, recovery communications, protocol messages, plock operations, and low-level send/receive counters.

## Important APIs/data structures
The file includes public DLM headers and `../../../fs/dlm/dlm_internal.h`, so trace payloads can inspect `struct dlm_ls`, `struct dlm_lkb`, `struct dlm_rsb`, `struct dlm_rcom`, message headers, and `struct plock_op`. Helper printers translate lock flags (`DLM_LKF_*`), lock modes (`DLM_LOCK_*`), status block flags, lkb flags, header commands, message versions, message types, and recovery-message types. Main tracepoints include `dlm_lock_start`, `dlm_lock_end`, `dlm_bast`, `dlm_ast`, `dlm_unlock_start`, `dlm_unlock_end`, `dlm_send_rcom`, `dlm_recv_rcom`, `dlm_send_message`, `dlm_recv_message`, `dlm_plock_read`, `dlm_plock_write`, `dlm_send`, and `dlm_recv`.

## Control flow
The lock and unlock events snapshot lockspace IDs, lock IDs, modes, flags, error codes, and resource names from either the existing resource (`lkb->lkb_resource`) or the submitted name argument. Message events flatten DLM protocol headers and bodies into scalar fields and dynamic resource-name arrays. `dlm_lock_end` contains a trace-local adjustment for kernel locks: `-EAGAIN` and `-EDEADLK` can be normalized to zero to match `dlm_lock()` return behavior.

## Dependencies
Dependencies include `<linux/dlm.h>`, `<linux/dlmconstants.h>`, `<uapi/linux/dlm_plock.h>`, `<linux/tracepoint.h>`, and DLM internal structures. It relies on trace helpers for symbolic enum rendering, hex string printing, and dynamic arrays.

## Integration points
The events integrate with fs/dlm locking, recovery, network transport, and userspace plock paths. They provide cross-node observability by including lockspace IDs, node IDs, protocol command/type/version data, and resource names.

## Risks
Because the tracepoints inspect internal DLM structures, layout or semantic changes in fs/dlm must be reflected here. Resource names are copied as raw dynamic bytes and printed as hex strings; incorrect lengths or missing names would reduce diagnostic value. Message tracepoints can add overhead on hot network-locking paths.

## Test/build signals
Compilation of DLM code with tracing enabled validates struct-field access and enum names. Runtime signals include enabling `dlm:*` events while running DLM lock, unlock, recovery, and plock tests across a cluster or test harness. ABI-sensitive changes should preserve event names and field meanings because userspace tracing tools may depend on them.
