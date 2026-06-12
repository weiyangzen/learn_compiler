# Research: sources/linux/drivers/gpu/drm/bridge/analogix/Makefile

## Purpose
The Analogix Makefile maps Analogix bridge Kconfig symbols to their corresponding driver objects.

## Important APIs/Data Structures
`analogix_dp-objs` composes the shared DP core from `analogix_dp_core.o`, `analogix_dp_reg.o`, and `analogix-i2c-dptx.o`. Conditional object rules build `analogix-anx6345.o`, `anx7625.o`, `analogix-anx78xx.o`, and `analogix_dp.o`.

## Control Flow
Kbuild evaluates `obj-$(CONFIG_DRM_ANALOGIX_...)` assignments and builds only enabled bridge drivers. The shared DP aggregate is included when `CONFIG_DRM_ANALOGIX_DP` is selected.

## Dependencies
It depends on symbols from `analogix/Kconfig` and source/object names in the same directory.

## Integration Points
This file provides the build path for the ANX6345 driver and shared Analogix DP support referenced by the parent bridge Makefile.

## Risks
If a concrete driver selects shared DP support but the aggregate list is incomplete, link failures or missing helper behavior follow. Object names must remain synchronized with file renames.

## Test/Build Signals
Per-symbol module builds and allmodconfig are sufficient build signals. Link success for `analogix_dp.o` validates the composite object list.
