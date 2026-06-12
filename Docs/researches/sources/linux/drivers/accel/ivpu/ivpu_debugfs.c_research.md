# Research: sources/linux/drivers/accel/ivpu/ivpu_debugfs.c

## Purpose
Builds the IVPU driver's debugfs control and observability surface, exposing firmware metadata, logs, recovery triggers, DVFS and tracing knobs, DCT controls, engine reset hooks, and BO/hardware scheduler state.

## Important APIs/Data Structures
- Show helpers expose `bo_list`, firmware name/version, trace capability/config, boot mode, reset counters, firewall IRQ count, and engine reset count.
- Debugfs file operations implement writable controls for `fw_dyndbg`, `fw_log` mark-read, profiling frequency, trace destination/component mask, trace level, forced recovery, engine reset/resume, DCT activity, and priority bands.
- `vdev_debugfs_list[]` registers the static DRM debugfs entries.
- `ivpu_debugfs_init(struct ivpu_device *vdev)` creates the full tree rooted at `vdev->drm.debugfs_root`.

## Control Flow
The file follows a standard debugfs pattern:
1. Read-only `show` helpers fetch state from `vdev`, firmware, PM, or JSM queries.
2. Writable file ops parse user input and update driver state or send JSM commands.
3. Several writes trigger device reset/recovery through `pci_try_reset_function()` or `ivpu_pm_trigger_recovery()`.
4. `ivpu_debugfs_init` registers all files, with extra nodes for 40XX+ hardware and fault injection.

## Dependencies
- Includes Linux debugfs and fault-injection headers, DRM debugfs helpers, `uapi/drm/ivpu_accel.h`, and local firmware/GEM/hardware/PM/JSM headers.
- Depends on JSM command helpers, PM runtime helpers, and BO/fw logging infrastructure.

## Integration Points
- Probe calls `ivpu_debugfs_init`.
- Trace configuration writes update `vdev->fw` fields and then call `ivpu_jsm_trace_set_config`.
- `fw_log` integrates with `ivpu_fw_log_print` and `ivpu_fw_log_mark_read`.
- Recovery and DCT nodes feed into PM and buttress code.

## Risks
- Debugfs writes can change live hardware state and trigger resets, so this is intentionally high-risk diagnostic surface.
- Some nodes rely on workarounds or cached state rather than firmware queries, notably `fw_trace_config`.
- Input parsing errors or missing privilege boundaries would have direct effect on device behavior.

## Test/Build Signals
- Build signal is gated by `CONFIG_DEBUG_FS`.
- Runtime signals are creation of all expected nodes, correct readback of firmware/hardware state, and successful execution of trace, DCT, and recovery controls.
