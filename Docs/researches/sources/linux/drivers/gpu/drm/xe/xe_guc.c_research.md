# Research: sources/linux/drivers/gpu/drm/xe/xe_guc.c

## Purpose

This file owns the high-level GuC lifecycle for a GT: early communication setup, firmware parameter construction, firmware reset/upload, minimal load for hwconfig, post-hwconfig initialization, communication enablement, suspend/resume, MMIO message exchange, opt-in feature KLVs, GuC-to-GuC buffer setup, and diagnostic printing.

## Important APIs/Data Structures

- Initialization APIs: `xe_guc_comm_init_early()`, `xe_guc_init_noalloc()`, `xe_guc_init()`, `xe_guc_init_post_hwconfig()`, and `xe_guc_post_load_init()`.
- Load/reset APIs: `xe_guc_reset()`, `xe_guc_min_load_for_hwconfig()`, `xe_guc_upload()`, and internal `__xe_guc_upload()`.
- Communication APIs: `xe_guc_enable_communication()`, `xe_guc_notify()`, `xe_guc_mmio_send_recv()`, `xe_guc_mmio_send()`, `xe_guc_self_cfg32()`, `xe_guc_self_cfg64()`, and `xe_guc_irq_handler()`.
- Runtime/control APIs: `xe_guc_softreset()`, `xe_guc_suspend()`, `xe_guc_runtime_suspend()`, `xe_guc_runtime_resume()`, `xe_guc_sanitize()`, `xe_guc_declare_wedged()`, and reset/stop/start wrappers.
- `guc->params`, `guc->fw`, `guc->log`, `guc->ads`, `guc->ct`, `guc->buf`, and `guc->g2g` are the main state areas touched.

## Control Flow

Initialization is multi-phase. `xe_guc_init_noalloc()` sets the host interrupt register and initializes CT noalloc state and relay state; VFs also bootstrap/query SR-IOV configuration. `xe_guc_init()` initializes firmware metadata, log/capture/ADS/CT allocations for PF/native operation, marks firmware loadable, registers cleanup actions, and builds initial pre-hwconfig parameters. `xe_guc_init_post_hwconfig()` may move allocations to VRAM, initializes CT post-hwconfig, rebuilds parameters with feature and WA flags, initializes submit, doorbell manager, PC/RC/activity, GuC buffer cache, and ADS post-hwconfig sizes.

Firmware load flows through `xe_guc_min_load_for_hwconfig()` or `xe_guc_upload()`. The minimal path populates minimal ADS, initializes early PC, uploads firmware, reads hwconfig, then enables communication. The full path populates ADS, optionally selects main GAMCTRL queues, and calls `__xe_guc_upload()`. Upload writes GuC params to scratch registers, prepares transfer registers, transfers RSA, uploads uCode, waits for `GUC_STATUS` ready, and updates firmware status.

`xe_guc_mmio_send_recv()` implements scratch-register HXG request/response exchange with retry, busy, failure, FLR-lost-message, and protocol checks. CT-based communication is enabled after IRQ/memirq setup via `xe_guc_ct_enable()`.

## Dependencies

The file depends on GuC ABI headers, GT/MMIO/register definitions, firmware helpers, ADS, CT, capture, log, submit, PC/RC, DB manager, relay, hwconfig, SR-IOV PF/VF, memirq, PM, workarounds, WOPCM, and BO/GGTT helpers.

## Integration Points

GuC is the hub for submission, page fault/reclaim handling, TLB invalidation completion, SR-IOV relay/control, HuC authentication, engine reset policy, power management, and debug printing. It coordinates with `xe_guc_ads.c` for firmware data, `xe_guc_ct.c` for CT transport, and `xe_guc_buf.c` for transient KLV buffers.

## Risks

Firmware parameter values are read only during GuC startup, so ordering is critical. MMIO request handling must distinguish busy, retry, migration, FLR loss, and protocol corruption. Reset workarounds and wait timeouts are platform-sensitive. VF and PF/native paths diverge significantly. G2G support is mostly disabled by policy, so dormant code still needs compile coverage but has limited runtime exercise.

## Test/Build Signals

Several functions allow error injection, including GuC init, wait, and MMIO send paths. Kunit-only G2G test code is included under `CONFIG_DRM_XE_KUNIT_TEST`. Runtime signals include GuC firmware status transitions, GuC load timing logs, scratch-register dump output from `xe_guc_print_info()`, CT enablement, and successful post-load submission enablement.
