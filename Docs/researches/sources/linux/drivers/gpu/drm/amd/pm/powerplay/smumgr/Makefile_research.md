# Research: sources/linux/drivers/gpu/drm/amd/pm/powerplay/smumgr/Makefile

## Purpose

This Makefile fragment lists the PowerPlay SMU manager object files and appends them to `AMD_POWERPLAY_FILES`. It is the build integration point for the SMU manager sub-component.

The file does not encode runtime behavior. Its role is to ensure the generic SMU manager and all ASIC-specific SMU manager implementations are compiled into the AMDGPU PowerPlay build.

## Important APIs and Data Structures

The important build variables are:

- `SMU_MGR`, a list of object files: generic `smumgr.o`, SMU8, Tonga, Fiji, Polaris10, Iceland, SMU7, Vega10, SMU10, CI, Vega12, VegaM, SMU9, and Vega20 manager objects.
- `AMD_PP_SMUMGR`, which prefixes every object with `$(AMD_PP_PATH)/smumgr/`.
- `AMD_POWERPLAY_FILES += $(AMD_PP_SMUMGR)`, which contributes these objects to the larger PowerPlay object list.

There are no C APIs or data structures in this file.

## Control Flow

Build flow is straightforward:

1. The parent AMDGPU/PowerPlay build includes this Makefile fragment.
2. `SMU_MGR` enumerates all SMU manager objects.
3. `addprefix` turns local object names into paths under `$(AMD_PP_PATH)/smumgr/`.
4. The resulting object paths are appended to `AMD_POWERPLAY_FILES`.
5. The parent build system compiles and links those objects according to its rules.

## Dependencies

The fragment depends on the parent build defining `AMD_PP_PATH` and consuming `AMD_POWERPLAY_FILES`.

It depends on each named `.c` file existing in the `smumgr` directory and on their symbols satisfying the PowerPlay SMU manager callback references used elsewhere.

It also depends on the surrounding kernel Kbuild environment for object compilation, include paths, and configuration selection.

## Integration Points

This file integrates the SMU manager directory with the wider PowerPlay build. Any ASIC-specific SMU manager added to the source tree must be listed here if the build system follows this static object-list pattern.

It also integrates with generic dispatch code: compiling `ci_smumgr.o`, `vega10_smumgr.o`, `vega12_smumgr.o`, and others makes their exported `pp_smumgr_func` tables available to hardware-manager selection code.

## Risks

The object list is unconditional in this fragment. If a listed source depends on configuration-specific definitions not present in a build, compile failures can appear even for ASICs not used at runtime.

Forgetting to add a new SMU manager object here would allow the source file to exist but not be linked, causing unresolved references or missing runtime support.

Removing or renaming an object without updating this file breaks the build immediately.

The ordering is not obviously dependency-driven, but duplicate symbols across managers would surface at link time because all objects are included in one list.

## Test and Build Signals

The primary signal is a successful AMDGPU PowerPlay build. Failures will typically be missing source/object paths, missing headers, unresolved symbols, or duplicate symbols.

After build success, runtime signals are indirect: hardware-manager code can select the expected SMU manager function table for each supported ASIC, including the CI manager represented by `ci_smumgr.o`.

Build-system changes should be tested by cleaning the PowerPlay objects and rebuilding so stale objects do not hide missing entries.
