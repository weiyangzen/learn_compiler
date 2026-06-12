# Research: sources/linux/drivers/gpu/drm/xe/xe_hw_engine.c

## Purpose
`xe_hw_engine.c` discovers, initializes, configures, and services Xe hardware engines. It maps engine IDs to MMIO bases and classes, filters fused or disabled engines, initializes register state and HW status pages, enables rings, dispatches engine interrupts, captures engine snapshots, and provides engine lookup and classification helpers.

## Important APIs/Data Structures
- Public APIs include early/full engine init, IRQ handling, ring enable, per-class mask lookup, snapshot capture/free/print, default LRC setup, reservation checks, class-to-string conversion, timestamp read, force-wake-domain lookup, engine MMIO access, and userspace class-instance lookup.
- `engine_infos[]` is the static table mapping `enum xe_hw_engine_id` to engine name, class, instance, IRQ offset, force-wake domain, and ring MMIO base.
- `struct xe_hw_engine` instances live in `gt->hw_engines` and are populated from `engine_infos`.
- Per-class scheduling properties live in `gt->eclass` and are initialized with defaults during early engine init.
- Register state is accumulated in `reg_sr`, `reg_whitelist`, and `reg_lrc`.

## Control Flow
- Early init reads media/copy/compute fuses, disables GSC engine if firmware is unavailable, applies configfs engine masks, validates timeout Kconfig values, and initializes each present engine's static metadata and register state.
- Full init applies engine register save/restore state, allocates a 4 KiB HWSP BO, creates an execlist port for non-uC submission or enables the GuC-backed ring, records reserved USM BCS instance, adjusts IDLEDLY workarounds, and registers managed cleanup.
- Logical instance mapping assigns compact per-class logical indices after physical engines are initialized.
- IRQ handling wakes user fences, invokes any engine-specific IRQ handler, and runs hardware fence IRQ work on user interrupts.
- Snapshot capture records engine identity, force-wake state, MMIO base, reservation state, and either locks matching GuC capture output or performs manual capture.
- Lookup converts UAPI engine class to internal class and queries the requested GT for a matching logical instance.

## Dependencies
- Depends on engine, GT, IRQ, force-wake, MMIO, BO, LRC, execlist, GuC capture, GSC, CCS mode, topology, configfs, tuning, workaround, RTP, register whitelist, scheduler job, SR-IOV, and uC firmware helpers.
- Uses engine and GT register definitions plus generated workaround metadata.
- Integrates with DRM managed cleanup and DRM printer diagnostics.

## Integration Points
- Called during GT bring-up before submission backends consume hardware engine metadata.
- Provides IRQ fanout from top-level GT interrupt handling to fence signaling and GSC special handling.
- Supplies engine masks and reservation checks to UAPI enumeration and queue placement logic.
- Feeds devcoredump/debug paths through snapshot capture and print helpers.
- Initializes hardware engine groups after all engines are initialized.

## Risks
- Engine fuse interpretation differs by graphics generation and platform; incorrect polarity or mask handling can expose absent engines.
- Force-wake must be held for engine-relative MMIO helpers; callers violating this can hit assertions or unreliable reads.
- Register save/restore and LRC state are platform/workaround-sensitive.
- Reserving OTHER class and USM copy engines affects userspace visibility and queue placement.
- Snapshot paths must coordinate with GuC capture ownership and SR-IOV VF accessibility limits.

## Test/Build Signals
- Build coverage should include platforms with render/copy/video/compute/GSC engines, MSI-X and non-MSI-X IRQs, GuC and execlist modes, and SR-IOV VF/PF branches.
- Runtime signals include correct engine enumeration, fused-off log messages, successful HWSP allocation, ring enablement, interrupt-driven fence signaling, and readable engine snapshots.
