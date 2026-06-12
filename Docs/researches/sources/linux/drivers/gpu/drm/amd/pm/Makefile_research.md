# Research: sources/linux/drivers/gpu/drm/amd/pm/Makefile

## Purpose

This Makefile wires the AMDGPU power-management subtree into the kernel build. It sets include paths, includes subcomponent makefiles, and adds the top-level PM manager objects to `AMD_POWERPLAY_FILES`.

## Important APIs/data structures

- `subdir-ccflags-y` adds include roots for AMD register headers, PM headers, SW SMU versions, PowerPlay headers, hardware managers, SMU managers, and legacy DPM.
- `AMD_PM_PATH = ../pm` is the relative object prefix used for local PM manager objects.
- `PM_LIBS = swsmu powerplay legacy-dpm` names PM subdirectories whose makefiles are included.
- `AMD_PM = $(addsuffix /Makefile,$(addprefix $(FULL_AMD_PATH)/pm/,$(PM_LIBS)))` constructs the included makefile paths.
- `PM_MGR = amdgpu_dpm.o amdgpu_pm.o amdgpu_dpm_internal.o` lists top-level PM manager objects.
- `AMD_PM_POWER = $(addprefix $(AMD_PM_PATH)/,$(PM_MGR))` prefixes object paths.
- `AMD_POWERPLAY_FILES += $(AMD_PM_POWER)` exports these objects to the broader AMDGPU build aggregation.

## Control flow

Kbuild evaluates include flags first, defines paths and object lists, includes the three PM sub-makefiles, then appends this directory's manager objects to `AMD_POWERPLAY_FILES`. The order matters because included sub-makefiles can contribute their own object lists under the same build environment.

## Dependencies

- Depends on `FULL_AMD_PATH` and `AMD_POWERPLAY_FILES` being defined by the parent AMDGPU build.
- Depends on existing makefiles under `pm/swsmu`, `pm/powerplay`, and `pm/legacy-dpm`.
- Depends on Kbuild variables such as `subdir-ccflags-y`.

## Integration points

- Bridges SW SMU, PowerPlay, and legacy DPM implementations into a single AMDGPU PM build.
- Ensures `amdgpu_dpm.o`, `amdgpu_pm.o`, and `amdgpu_dpm_internal.o` are compiled with include paths that expose both common AMDGPU headers and PM implementation-specific headers.
- The include directories for `smu11`, `smu12`, `smu13`, `smu14`, and `smu15` indicate support for multiple SMU generation implementations under the same PM umbrella.

## Risks

- Missing or incorrect `FULL_AMD_PATH` breaks both include resolution and sub-makefile inclusion.
- Include path order can affect which same-named generated headers or PM headers are resolved.
- Adding a PM object here without corresponding prototypes or build dependencies can produce unresolved symbols only in some configuration combinations.
- The `pm/powerplay/smumgr\` line relies on the trailing backslash joining the include list; whitespace mistakes in this area can silently alter flags.

## Test/build signals

- Build signals are successful Kbuild evaluation and compilation of the PM subtree.
- A focused signal is that `amdgpu_dpm.o`, `amdgpu_pm.o`, and `amdgpu_dpm_internal.o` appear in the object list used for AMDGPU.
- Configuration coverage should include SW SMU, PowerPlay, and legacy DPM paths because this Makefile includes all three subtrees.
