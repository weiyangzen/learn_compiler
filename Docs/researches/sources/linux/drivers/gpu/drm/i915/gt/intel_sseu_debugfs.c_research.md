# Research: sources/linux/drivers/gpu/drm/i915/gt/intel_sseu_debugfs.c

## Purpose
`intel_sseu_debugfs.c` exposes i915 SSEU availability, live power-gated status, and topology through GT debugfs files. It compares static `gt->info.sseu` topology against live register-derived enabled state.

## Important APIs/data structures
- `intel_sseu_status()` prints static device info and live device status for Gen8+ platforms.
- `intel_sseu_debugfs_register()` registers `sseu_status` and `sseu_topology` debugfs files.
- Platform status helpers include `cherryview_sseu_device_status()`, `bdw_sseu_device_status()`, `gen9_sseu_device_status()`, and `gen11_sseu_device_status()`.
- `i915_print_sseu_info()` formats common slice/subslice/EU and power-gating fields.

## Control flow
`intel_sseu_status()` rejects pre-Gen8 with `-ENODEV`, prints available topology from `gt->info.sseu`, allocates a temporary `sseu_dev_info`, copies maximum topology dimensions, takes a runtime PM wakeref, dispatches to a platform-specific live status reader, prints enabled status, frees the temporary state, and returns. The debugfs show functions call either `intel_sseu_status()` or `intel_sseu_print_topology()` using the `intel_gt` stored in `seq_file->private`.

## Dependencies
The file depends on Linux bitmap/string helpers, DRM printing, i915 platform macros, GT debugfs helpers, GT register definitions, runtime PM wakerefs, uncore MMIO reads, and SSEU helpers from `intel_sseu.h`.

## Integration points
It registers GT debugfs entries via `intel_gt_debugfs_register_files()`. It consumes `gt->info.sseu` populated by `intel_sseu_info_init()` and delegates topology printing back to `intel_sseu.c`.

## Risks
The live status paths are generation-specific and read power-gating ACK registers with different meanings. Gen11 has a FIXME noting that the valid subslice mask may omit ACKs. The temporary `sseu_dev_info` must be initialized with the same dimensions as static topology or the printed live counts can be misleading.

## Test/build signals
There is no direct selftest include. Build coverage comes from debugfs registration and SSEU helper linkage. Runtime signals include `-ENODEV` for unsupported platforms, `-ENOMEM` for allocation failure, and debugfs-visible output for manual validation.
