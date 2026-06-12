# Research: sources/linux/drivers/ras/amd/atl/Makefile

## Purpose
This Makefile builds the AMD Address Translation Library composite object from ATL source files and optional PRM support.

## Important APIs/Data Structures
- `amd_atl-y` includes `access.o`, `core.o`, `dehash.o`, `denormalize.o`, `map.o`, `system.o`, and `umc.o`.
- `amd_atl-$(CONFIG_AMD_ATL_PRM) += prm.o`.
- `obj-$(CONFIG_AMD_ATL) += amd_atl.o`.

## Control Flow
- There is no runtime flow. Kbuild links listed objects into `amd_atl.o` when `CONFIG_AMD_ATL` is enabled.

## Dependencies
- Relies on source files in the same directory and Kconfig symbols from `Kconfig`.
- The listed objects share `internal.h` and register-field definitions.

## Integration Points
- Produces the module/object initialized by `core.c`.
- Optional `prm.o` adds ACPI PRM translation integration when configured.

## Risks
- The Makefile references files beyond this work item (`map.o`, `system.o`, `umc.o`, `prm.o`); reports here are limited to listed source files, so full module behavior depends on additional code.
- Object list order can matter for initialization and symbol resolution in composite objects.

## Test/Build Signals
- `CONFIG_AMD_ATL=m/y` should build `amd_atl.o`.
- `CONFIG_AMD_ATL_PRM=y` should include `prm.o`; otherwise it should be omitted.
