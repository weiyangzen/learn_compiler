# Research: sources/linux/drivers/gpu/drm/imagination/pvr_fw_trace.h

## Purpose
`pvr_fw_trace.h` declares firmware trace buffer state and the public trace lifecycle/debugfs APIs.

## Important APIs/data structures
It defines `struct pvr_fw_trace_buffer`, which pairs a firmware buffer object, CPU mapping, and FWIF trace-buffer-space pointer, and `struct pvr_fw_trace`, which owns the trace-control object, control mapping, per-thread buffers, and active group mask. Public APIs are `pvr_fw_trace_init()`, `pvr_fw_trace_fini()`, and `pvr_fw_trace_debugfs_init()`.

## Control flow
Firmware core code initializes trace state during FWIF structure creation, uses the resulting trace-control firmware address in SYSINIT, and finalizes trace buffers during firmware teardown. Debugfs setup later exposes per-thread readers and the group-mask control.

## Dependencies
The header includes DRM file declarations, Linux types, and Rogue FWIF trace definitions. It forward-declares `pvr_device`, firmware objects, FWIF trace structures, and debugfs dentry.

## Integration points
`struct pvr_fw_device` embeds `struct pvr_fw_trace`. The trace-control object is passed to firmware during boot, while debugfs initialization exposes the same state to userspace diagnostics.

## Risks
The buffer array is sized by `ROGUE_FW_THREAD_MAX`; firmware and driver must agree on thread count and trace-control array shape. CPU mappings stored in this structure are long-lived and must be released exactly once by `pvr_fw_trace_fini()`.

## Test/build signals
Build coverage should catch FWIF trace structure changes and array-size mismatches. Runtime signals include allocated trace buffers for each firmware thread and no firmware object leaks during trace finalization.
