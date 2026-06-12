# Research: sources/linux/drivers/gpu/drm/i915/gvt/debugfs.c

## Purpose
`debugfs.c` exposes GVT and per-vGPU diagnostic controls through debugfs. It reports tracked MMIO differences, exposes a non-privileged batch-buffer scan mask, reports vGPU status bits, and creates/removes debugfs directories.

## Important APIs and Data Structures
Public APIs are `intel_gvt_debugfs_init()`, `intel_gvt_debugfs_clean()`, `intel_gvt_debugfs_add_vgpu()`, and `intel_gvt_debugfs_remove_vgpu()`. Internal structures `mmio_diff_param` and `diff_mmio` collect physical-vs-virtual MMIO differences. File operations come from `DEFINE_SHOW_ATTRIBUTE(vgpu_mmio_diff)` and `DEFINE_DEBUGFS_ATTRIBUTE()` for `scan_nonprivbb` and `status`.

## Control Flow
GVT init creates the `gvt` debugfs root and `num_tracked_mmio`. Per-vGPU add creates `vgpuN` and files `mmio_diff`, `scan_nonprivbb`, and `status`. Reading `mmio_diff` locks GVT state, walks tracked MMIOs under MMIO context lock and hardware access wakeref, records differences, sorts them by offset, prints them, then frees temporary nodes. Cleanup removes directories recursively.

## Dependencies
The file depends on Linux debugfs, seq_file, list sorting, GVT tracked-MMIO iteration, uncore MMIO reads, virtual MMIO accessors, scheduler lock state, and DRM debugfs root ownership.

## Integration Points
The command parser uses `vgpu->scan_nonprivbb`, which can be adjusted through debugfs. Developers can compare host and vGPU MMIO state via `mmio_diff` while debugging GVT context switching and MMIO emulation.

## Risks
`mmio_diff` allocates nodes with `GFP_ATOMIC` while walking MMIOs and may fail under pressure. The unsafe debugfs files rely on object lifetime discipline during removal. Hardware MMIO reads require correct locking and wakeref ordering.

## Test and Build Signals
Runtime signals include presence of `gvt/num_tracked_mmio`, `gvt/vgpuN/mmio_diff`, `scan_nonprivbb`, and `status` in debugfs. Reading `mmio_diff` should produce total and diff counts without lock warnings or allocation failures.
