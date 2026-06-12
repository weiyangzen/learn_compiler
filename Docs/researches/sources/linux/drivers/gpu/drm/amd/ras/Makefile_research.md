# Research: sources/linux/drivers/gpu/drm/amd/ras/Makefile

## Purpose

This makefile wires the AMDGPU RAS subtree into the driver build. It chooses the RAS manager subdirectory, adds include paths for `rascore` and the manager layer, and includes the makefiles that append RAS objects to `AMD_GPU_RAS_FILES`.

## Important APIs/Data Structures

- `AMD_GPU_RAS_MGR` defaults to `ras_mgr` when unset.
- `subdir-ccflags-y` adds include directories for `$(AMD_GPU_RAS_FULL_PATH)/rascore` and `$(AMD_GPU_RAS_FULL_PATH)/$(AMD_GPU_RAS_MGR)`.
- `RAS_LIBS = $(AMD_GPU_RAS_MGR) rascore` defines the two RAS library sections included by this build glue.
- `AMD_RAS` expands each selected library directory to its `Makefile`, then `include $(AMD_RAS)` imports their object lists.

## Control Flow

- During Kbuild evaluation, this file establishes include search paths, computes the RAS component makefiles, and includes them.
- The included manager and core makefiles append object files to the shared `AMD_GPU_RAS_FILES` variable consumed by the parent AMDGPU build.

## Dependencies

- Requires `AMD_GPU_RAS_FULL_PATH` and `AMD_GPU_RAS_PATH` to be defined by the parent AMDGPU make context.
- Depends on valid `ras_mgr/Makefile` and `rascore/Makefile` files under the selected full path.
- Assumes the selected manager directory exports headers compatible with `rascore`.

## Integration Points

- This file is the build bridge between the AMDGPU driver and the split RAS implementation.
- The configurable `AMD_GPU_RAS_MGR` variable allows another manager directory to be substituted without changing the core makefile.
- Include paths let manager and core files include shared headers such as `ras.h`, `ras_sys.h`, and manager-specific AMDGPU wrappers.

## Risks

- Incorrect path variables cause silent omission or hard include failures for the entire RAS object list.
- Replacing `AMD_GPU_RAS_MGR` requires the substitute directory to provide a makefile and compatible system wrappers.
- Because this file includes subordinate makefiles directly, variable naming collisions can affect parent build state.

## Test/Build Signals

- Build signal: `AMD_GPU_RAS_FILES` contains both manager and rascore object paths after this makefile is evaluated.
- Failure signal: missing include directories, unresolved RAS symbols, or absent object files indicate parent path or `AMD_GPU_RAS_MGR` configuration errors.
