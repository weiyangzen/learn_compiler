# Research: sources/linux/drivers/gpu/drm/i915/i915_sysfs.c

## Purpose
`i915_sysfs.c` creates and removes i915 sysfs entries, including L3 parity remap binary attributes and the GT sysfs directory. It also provides a helper to map a kernel device back to `drm_i915_private`.

## Important APIs/data structures
Public functions are `kdev_minor_to_i915()`, `i915_setup_sysfs()`, and `i915_teardown_sysfs()`. Static pieces include `l3_access_valid()`, `i915_l3_read()`, `i915_l3_write()`, and two `struct bin_attribute` definitions for `l3_parity` and `l3_parity_slice_1`.

## Control flow
Setup creates L3 parity bin files if `HAS_L3_DPF()` is true, adds slice 1 for multi-slice devices, creates a `gt` kobject, initializes GPU error sysfs, and adds engine sysfs entries. L3 reads validate alignment/range and copy remap data under the GEM contexts lock. Writes allocate or reuse remap storage, copy aligned data, and mark all contexts for slice remapping. Teardown removes error sysfs, bin files, and the GT kobject.

## Dependencies
It depends on Linux device/sysfs/module/stat helpers, DRM print, GT RC6/RPS/sysfs engine headers, Intel GT regs, and `i915_drv.h`.

## Integration points
Userspace sysfs, context remapping, GPU error reporting, engine sysfs, and L3 parity handling integrate here.

## Risks
L3 access is hardware-specific and must reject unsupported, unaligned, or out-of-range offsets. The write path defers actual remapping until context switch and notes that an ideal GPU reset is still a TODO.

## Test/build signals
Build catches bin attribute signatures. Runtime signals are sysfs file creation logs, valid read/write return values, and context remap behavior on supported Gen7 L3 DPF platforms.
