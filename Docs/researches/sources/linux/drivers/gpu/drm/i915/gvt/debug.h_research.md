# Research: sources/linux/drivers/gpu/drm/i915/gvt/debug.h

## Purpose
`debug.h` centralizes GVT logging macros with consistent prefixes for errors and subsystem-specific debug messages.

## Important APIs and Data Structures
The file defines `gvt_err()`, `gvt_vgpu_err()`, and debug macros for core, irq, mm, mmio, display, execlist, scheduler, render, and command parser categories. There are no data structures.

## Control Flow
The macros expand directly to `pr_err()` or `pr_debug()`. `gvt_vgpu_err()` conditionally includes the vGPU id when a valid `vgpu` variable is in scope and falls back to a generic prefix when it is null or an error pointer.

## Dependencies
The macros depend on Linux printk APIs and assume the caller has a visible `vgpu` identifier for `gvt_vgpu_err()`.

## Integration Points
All GVT components can include this header to produce consistent diagnostic output. Command parser, resource allocation, display, dmabuf, and config-space code use these macros for runtime error and debug signals.

## Risks
`gvt_vgpu_err()` relies on a variable name rather than an explicit argument, which is convenient but fragile. Debug macros use dynamic debug/pr_debug behavior, so messages may be compiled in but not visible unless enabled.

## Test and Build Signals
Build failures occur if `gvt_vgpu_err()` is used where no `vgpu` variable exists. Runtime signals are the prefixed `gvt:` logs.
