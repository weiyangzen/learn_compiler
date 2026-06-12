# Research: sources/linux/drivers/gpu/drm/amd/display/amdgpu_dm/dc_fpu.h

## Purpose
This header declares DC FPU protection helpers and defines the macros used by non-FPU compilation units to safely enter and leave kernel FPU regions.

## Important APIs/Data Structures
It declares `dc_assert_fp_enabled`, `dc_is_fp_enabled`, `dc_fpu_begin`, and `dc_fpu_end`. It defines `DC_FP_START`, `DC_FP_END`, and `DC_RUN_WITH_PREEMPTION_ENABLED`.

## Control Flow
For normal compilation units, `DC_FP_START/END` wrap calls with `__func__` and `__LINE__`. When `CONFIG_DRM_AMD_DC_FP` is enabled, `DC_RUN_WITH_PREEMPTION_ENABLED` temporarily exits an active FPU region around arbitrary code, then re-enters it. When `_LINUX_FPU_COMPILATION_UNIT` is defined, FPU macros become `BUILD_BUG()` to prevent use inside FPU implementation files.

## Dependencies
The header depends on the implementation in `dc_fpu.c`, kernel `BUILD_BUG`, and the `CONFIG_DRM_AMD_DC_FP` configuration symbol.

## Integration Points
DC and AMD DM code uses these macros around floating-point sections, especially DCN calculation code. The preemption-enabled macro supports calls that cannot run while preemption is disabled by the FPU guard.

## Risks
The `code` macro argument is executed inline and must be safe under the caller's locking and error-flow assumptions. Misnested manual calls can break recursion tracking. The build-time guard relies on `_LINUX_FPU_COMPILATION_UNIT` being set correctly for implementation units.

## Test/Build Signals
Build matrix should include FP-enabled and FP-disabled configurations. Runtime signals come from balanced `dcn_fpu` trace events and lack of FPU assertion failures.
