# Research: sources/linux/drivers/gpu/drm/amd/display/dc/hwss/dcn351/Makefile

## Purpose

This Makefile fragment registers the DCN351 hardware sequencer source objects with the AMD Display build.

## Important APIs and Data Structures

- `DCN351 = dcn351_hwseq.o dcn351_init.o` lists the DCN351 object files.
- `AMD_DAL_DCN351 = $(addprefix $(AMDDALPATH)/dc/dcn351/,$(DCN351))` prefixes the object list with the AMD Display path.
- `AMD_DISPLAY_FILES += $(AMD_DAL_DCN351)` appends DCN351 objects to the overall display driver build list.

## Control Flow

There is no runtime control flow. Build flow is variable expansion: object names are collected, prefixed, then appended to the global AMD display file list consumed by the parent kernel build system.

## Dependencies

The fragment depends on parent makefiles defining `AMDDALPATH` and consuming `AMD_DISPLAY_FILES`. It assumes the DCN351 source files compile into `dcn351_hwseq.o` and `dcn351_init.o`.

## Integration Points

- Integrates the DCN351 hardware sequencer implementation and constructor into the AMD Display driver build.
- Must be included by a higher-level Makefile that decides when DCN351 support is part of the kernel configuration.

## Risks

- The prefix path uses `dc/dcn351/`, while the inspected source path is under `dc/hwss/dcn351/`; this may be correct for the parent build's `AMDDALPATH` conventions or may indicate a path mismatch that should be checked against nearby DCN makefile patterns.
- Omitting one object would produce unresolved callback symbols when DCN351 construction is enabled.
- Adding objects here without corresponding source files breaks the build.

## Test and Build Signals

- Kernel/driver build is the primary signal: both `dcn351_hwseq.o` and `dcn351_init.o` should be compiled and linked when DCN351 is enabled.
- A build failure referencing missing DCN351 constructor or PG functions would point to this file or parent inclusion logic.
