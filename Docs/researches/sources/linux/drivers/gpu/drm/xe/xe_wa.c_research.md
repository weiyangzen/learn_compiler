# Research: sources/linux/drivers/gpu/drm/xe/xe_wa.c

## Purpose
`xe_wa.c` centralizes hardware workaround definitions and processing for Xe devices, GTs, engines, LRC/default-context state, out-of-band workaround tracking, dump output, and rare tile-level workaround programming.

## Important APIs/data structures
- Workaround tables are `gt_was[]`, `engine_was[]`, `lrc_was[]`, generated `oob_was[]`, and generated `device_oob_was[]`.
- Public processing APIs are `xe_wa_process_device_oob()`, `xe_wa_process_gt_oob()`, `xe_wa_process_gt()`, `xe_wa_process_engine()`, and `xe_wa_process_lrc()`.
- Initialization/dump APIs are `xe_wa_device_init()`, `xe_wa_gt_init()`, `xe_wa_device_dump()`, and `xe_wa_gt_dump()`.
- `xe_wa_apply_tile_workarounds()` handles non-GT tile-level MMIO workarounds.
- Tables use Xe RTP macros to match platform/IP/step/engine rules and emit register set/clear/field actions.

## Control flow
- Device and GT init allocate bitmaps for active workaround tracking using DRM-managed allocation.
- OOB processing evaluates generated RTP rules and records active bits in device or GT tracking bitmaps.
- GT, engine, and LRC processing evaluate static RTP tables and write matching register programming into save/restore register lists (`reg_sr`, `hwe->reg_sr`, or `hwe->reg_lrc`).
- Dump functions iterate active bitmaps and print workaround names.
- Tile workaround application skips SR-IOV VFs and conditionally applies the `22010954014` side-clock-disable MMIO RMW when the device OOB bit is active.

## Dependencies
- Depends on generated headers/sources `xe_device_wa_oob.*` and `xe_wa_oob.*`, Xe RTP infrastructure, register definitions, DRM managed memory, KUnit visibility, fault injection, force-wake/MMIO types, platform/step helpers, GT and hardware engine types, and SR-IOV checks.

## Integration points
- Called during PCI/device/GT/engine initialization and reset/resume paths to populate register programming lists.
- OOB bits are queried through `XE_GT_WA()` and `XE_DEVICE_WA()` macros from `xe_wa.h` by code outside central RTP processing.
- LRC workarounds integrate with default context creation; engine/GT workarounds integrate with GuC ADS or register save/restore programming.

## Risks
- Workaround applicability is hardware-version and stepping-sensitive; range-based RTP rules require review when enabling new intermediate IP versions.
- Generated OOB table counts are compile-time asserted; generated files must match headers.
- Active bitmap allocation sizes must match table sizes; dump/process code assumes initialization has run.
- Some actions intentionally skip read verification (`XE_RTP_NOCHECK` or no read mask), reducing runtime detection of programming failures.
- Tile-level MMIO workaround is outside RTP and must remain rare to avoid duplicate workaround mechanisms.

## Test/build signals
- `static_assert()` validates generated OOB table sizes.
- `xe_wa_process_gt()` is exported for KUnit and `xe_wa_gt_init()` allows error injection.
- Build depends on generated workaround files being present.
