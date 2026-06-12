# Research: sources/linux/drivers/gpu/drm/xe/xe_guc_pagefault.c

## Purpose
Adapts GuC page-fault G2H messages to the generic Xe pagefault layer and sends GuC page-fault response descriptors after handling.

## Important APIs/Data Structures
- `xe_guc_pagefault_handler()` parses a GuC pagefault descriptor into `struct xe_pagefault`.
- `guc_ack_fault()` builds `XE_GUC_ACTION_PAGE_FAULT_RES_DESC` replies using the original producer message fields.
- `guc_pagefault_ops` supplies the pagefault-layer acknowledgement callback.

## Control Flow
The handler validates the message length against `struct xe_guc_pagefault_desc`, fills consumer fields such as page address, ASID, access type, fault type/level, engine class, and instance, stores the original dwords in the producer side, and calls `xe_pagefault_handler()`. When the pagefault layer acknowledges, `guc_ack_fault()` extracts GuC fields from the saved producer message and sends a CT response descriptor.

## Dependencies
Depends on GuC action ABI, GuC CT send, firmware pagefault bitfield definitions from `xe_guc_fwif.h`, and Xe pagefault core/types.

## Integration Points
GuC CT G2H dispatch calls this handler for page fault events. The generic Xe pagefault subsystem invokes the producer `ack_fault` op. GuC firmware consumes the page fault response descriptor.

## Risks
A comment notes that GuC access/fault values currently match Xe pagefault enums; if either enum changes, explicit remapping is needed. The reply success bit uses `!!err`, which should be checked against firmware semantics when changing error handling. Length mismatches return `-EPROTO`.

## Test/Build Signals
Build validates descriptor sizes against `XE_PAGEFAULT_PRODUCER_MSG_LEN_DW`. Runtime signals are pagefault handling under GPUVM faults, correct replay/failure behavior, and absence of CT protocol errors.
