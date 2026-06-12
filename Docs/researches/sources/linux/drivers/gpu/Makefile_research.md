# Research: sources/linux/drivers/gpu/Makefile

## Purpose

This Makefile is the top-level build dispatcher for GPU-related kernel drivers and helpers. It ensures the generic GPU buddy allocator is linked before dependent GPU/DRM code and then descends into major GPU subdirectories.

## Important APIs/Data Structures

The key build rule is `obj-$(CONFIG_GPU_BUDDY) += buddy.o`. Other rules add `host1x/`, `drm/`, `vga/`, `tests/`, `ipu-v3/`, `trace/`, and `nova-core/` depending on configuration.

## Control Flow

Kbuild evaluates configuration symbols and appends object files or subdirectories. The comment notes that `buddy.o` must come first because other drivers use it, and that link order matters for built-in host1x/tegra initialization.

## Dependencies

This file depends on Kbuild variables and configuration symbols such as `CONFIG_GPU_BUDDY`, `CONFIG_IMX_IPUV3_CORE`, `CONFIG_TRACE_GPU_MEM`, and `CONFIG_NOVA_CORE`.

## Integration Points

It integrates the generic allocator from `drivers/gpu/buddy.c` with downstream DRM and GPU drivers. It also dispatches to `drivers/gpu/drm/Makefile`, making DRM configuration part of the broader GPU build.

## Risks

Link order is an explicit risk. Moving `buddy.o` after users can break built-in kernels if unresolved initialization or symbol ordering assumptions matter. Adding unconditional subdirectories can also enlarge builds unexpectedly.

## Test/Build Signals

Build signals include `buddy.o` being compiled when `CONFIG_GPU_BUDDY` is enabled and the DRM subtree being visited through `obj-y += ... drm/ ...`. A built-in DRM configuration should link successfully with buddy users after this object ordering.
