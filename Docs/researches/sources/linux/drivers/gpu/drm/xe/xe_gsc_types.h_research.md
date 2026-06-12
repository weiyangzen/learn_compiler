# Research: sources/linux/drivers/gpu/drm/xe/xe_gsc_types.h

## Purpose
`xe_gsc_types.h` defines `struct xe_gsc`, the per-GT state object for GSC firmware, asynchronous work, submission, and proxy communication.

## Important APIs and Data Structures
`struct xe_gsc` contains `struct xe_uc_fw fw`, firmware `security_version`, a private firmware BO, a default GSC exec queue, an ordered workqueue, one work item, a spinlock-protected `work_actions` mask, and the nested `proxy` state. Work action bits are `GSC_ACTION_FW_LOAD`, `GSC_ACTION_SW_PROXY`, and `GSC_ACTION_ER_COMPLETE`. Proxy state includes the MEI component pointer, mutex, flags, BO, iosys maps to/from GSC, and CPU buffers to/from CSME.

## Control Flow
The type supports a lifecycle where firmware metadata is initialized first, private BO/queue/workqueue are allocated after hwconfig, work actions are set by load and interrupt paths, and proxy state is populated during proxy init and component binding.

## Dependencies
The type depends on iosys maps, mutexes, spinlocks, workqueues, uC firmware types, and Xe device type definitions. It forward-declares BO, exec queue, and MEI component types.

## Integration Points
The enclosing `struct xe_gt` embeds this object under `gt->uc.gsc`. `xe_gsc.c`, `xe_gsc_proxy.c`, `xe_gsc_submit.c`, and debugfs code all operate on this structure.

## Risks
`work_actions` must be accessed under `lock`; proxy component access must be under `proxy.mutex`. The BO and queue fields are only valid after post-hwconfig init. Proxy maps assume the channel BO is split exactly as the proxy implementation expects.

## Test and Build Signals
Build validates that all users agree on the embedded layout. Runtime validation is correct sequencing of firmware load, proxy traffic, and worker flushes without use-after-free during device removal.
