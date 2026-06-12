# Research: sources/linux/drivers/gpu/drm/amd/display/dc/os_types.h

## Purpose
This header provides Linux-kernel OS type and diagnostic glue for AMD Display Core, including kernel includes, endian tags, logging macros, FPU support inclusion, assertions, and debugger break hooks.

## Important APIs/Data Structures
- Endian macros define `BIGENDIAN_CPU` or `LITTLEENDIAN_CPU` from architecture byte-order defines.
- `dm_output_to_console()` and `dm_error()` wrap DRM logging.
- `dc_breakpoint()`, `ASSERT_CRITICAL()`, `ASSERT()`, `BREAK_TO_DEBUGGER()`, and `DC_ERR()` centralize debug break and warning behavior.
- Conditional `CONFIG_DRM_AMD_DC_FP` inclusion exposes Display Core FPU helpers.

## Control Flow
This file is macro-only. Assertion macros evaluate expressions at runtime, issue `WARN_ON` or `WARN_ON_ONCE`, and call `dc_breakpoint()` when kernel DC debugging is enabled. `BREAK_TO_DEBUGGER()` logs function and line before the optional breakpoint.

## Dependencies
It includes Linux allocation, KGDB, delay, memory, vmalloc, byteorder, DRM DP helper, DRM device/print, and `cgs_common.h`. FPU support depends on `amdgpu_dm/dc_fpu.h` when floating-point DC support is enabled.

## Integration Points
Display Core source files use these macros for allocation-visible types, logging, assertions, and low-level debug behavior. OPTC, PG, and resource code in this work item call `ASSERT()`, `BREAK_TO_DEBUGGER()`, and `dm_error()`.

## Risks
Assertion behavior differs by kernel config: debug builds may break into KGDB, while non-debug builds only warn/log. `ASSERT()` uses `WARN_ON_ONCE`, so repeated failures may be hidden after the first occurrence. This header sits widely in the include graph, so include or macro changes have broad build impact.

## Test/Build Signals
Build signals include successful inclusion across Display Core with and without `CONFIG_DRM_AMD_DC_FP` and `CONFIG_DEBUG_KERNEL_DC`. Runtime signals include expected DRM logs, WARN splats on failed assertions, and KGDB breakpoints only in configured debug kernels.
