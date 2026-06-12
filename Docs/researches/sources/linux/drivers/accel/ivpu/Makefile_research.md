# Research: sources/linux/drivers/accel/ivpu/Makefile

## Purpose
Defines how the `intel_vpu` kernel module is assembled, including mandatory object files, optional debugfs/coredump objects, and debug compile flags.

## Important APIs/Data Structures
- `intel_vpu-y` lists the core object set for the module: driver, firmware, GEM, hardware, IPC, MMU, scheduler, PM, sysfs, and tracing pieces.
- `intel_vpu-$(CONFIG_DEBUG_FS)` conditionally adds `ivpu_debugfs.o`.
- `intel_vpu-$(CONFIG_DEV_COREDUMP)` conditionally adds `ivpu_coredump.o`.
- `obj-$(CONFIG_DRM_ACCEL_IVPU)` exposes the final module target.
- `subdir-ccflags-$(CONFIG_DRM_ACCEL_IVPU_DEBUG) += -DDEBUG` injects debug compilation flags.
- `CFLAGS_ivpu_trace_points.o = -I$(src)` provides an extra include path for trace point compilation.

## Control Flow
Build flow is straightforward:
1. Kconfig enables `CONFIG_DRM_ACCEL_IVPU`.
2. The Makefile expands the mandatory object list.
3. Optional symbols pull in debugfs and coredump support.
4. Debug builds add `-DDEBUG` to the subdirectory.

## Dependencies
- Depends on `Kconfig` symbols defined in the same directory and shared kernel build variables.
- Encodes file-level linkage relationships among the listed `.c` files.

## Integration Points
- Controls whether `ivpu_debugfs.c` and `ivpu_coredump.c` are even compiled, which explains the stubbed headers for those features.
- Ties the driver into kernel tracing infrastructure via `ivpu_trace_points.o`.

## Risks
- Object list drift is a common maintenance risk; forgetting to add a new implementation file leaves code unbuilt.
- Optional object gating must remain aligned with header stubs and `#ifdef` usage.

## Test/Build Signals
- The strongest signal is a clean module build with and without `CONFIG_DEBUG_FS` and `CONFIG_DEV_COREDUMP`.
- Link errors or missing symbol failures would expose stale object lists quickly.
