# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/mxgpu_ai.c

## Purpose
This file implements AI-generation MxGPU/SR-IOV mailbox operations for AMDGPU virtual functions. It sends requests to the physical function, polls or handles mailbox events, manages mailbox IRQ registration, schedules reset/bad-page work, and exports virtualization callbacks through `xgpu_ai_virt_ops`.

## Important APIs/Data Structures
The exported public objects/functions are `xgpu_ai_virt_ops`, `xgpu_ai_mailbox_set_irq_funcs()`, `xgpu_ai_mailbox_add_irq_id()`, `xgpu_ai_mailbox_get_irq()`, and `xgpu_ai_mailbox_put_irq()`. It uses `enum idh_request` and `enum idh_event` from `mxgpu_ai.h`, `struct amdgpu_virt` work items (`flr_work`, `req_bad_pages_work`, `handle_bad_pages_work`), `struct amdgpu_irq_src_funcs` for ACK/receive IRQs, and `struct amdgpu_reset_context` for host FLR recovery.

## Control Flow
Mailbox transmit clears the valid bit until stale ACK is gone, writes request/data dwords, sets valid, polls ACK, then clears valid. Access requests optionally wait for `IDH_READY_TO_ACCESS_GPU` or init-data-ready messages and store checksum/init-data metadata. Reset access retries up to `AI_MAILBOX_POLL_MSG_REP_MAX`. Receive IRQs peek the message and branch: bad-page events schedule data-exchange work, unrecoverable errors mark RAS RMA and schedule FLR, FLR notification schedules reset-domain work, query-alive is ACKed, and polling-owned events are ignored. IRQ get registers both receive and ACK interrupts and initializes work structs.

## Dependencies
The file depends on AMDGPU core, NBIO 6.1, GC 9.0, MP 9.0, SOC15, Vega10 IH, `soc15_common.h`, `mxgpu_ai.h`, and `amdgpu_reset.h`. It uses no-KIQ register accessors for mailbox dwords, byte accessors for mailbox control bits, reset-domain locking/scheduling, RAS context lookup, and SR-IOV runtime checks.

## Integration Points
`xgpu_ai_virt_ops` plugs into AMDGPU virtualization operations for full GPU access, release, reset, ready/wait reset, message transmit, init data, RAS poison, and RAS interrupt detection. IRQ setup integrates with `amdgpu_irq_add_id/get/put` using BIF client IDs 135 and 138. Bad-page and FLR flows integrate with data exchange, bad-page request handling, reset-domain scheduling, and GPU recovery.

## Risks
Mailbox protocol timing is fragile: ACK polling uses busy delays, message polling sleeps up to six seconds, and stale ACK clearing can loop while logging rate-limited errors. `xgpu_ai_send_access_requests()` ignores a failed init-data-ready poll and returns success for that branch. `xgpu_ai_mailbox_peek_msg()` is documented as IRQ-only but is also used by `wait_reset()` and RAS interrupt detection. Work scheduling depends on reset-domain lock availability and can silently skip if `down_read_trylock()` fails.

## Test/Build Signals
Build signals include matching NBIO mailbox register names, IRQ source callback signatures, and `amdgpu_virt_ops` members. Runtime signals include successful PF ACKs for init/fini/reset requests, checksum key retrieval for init/reset access, receive IRQs for FLR and RAS events, reset-domain work execution, and successful IRQ add/get/put cleanup.
