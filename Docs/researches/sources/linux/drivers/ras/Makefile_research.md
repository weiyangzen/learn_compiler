# Research: sources/linux/drivers/ras/Makefile

## Purpose
This Makefile maps RAS Kconfig symbols to top-level RAS object files and always descends into the AMD ATL subdirectory.

## Important APIs/Data Structures
- `obj-$(CONFIG_RAS) += ras.o`
- `obj-$(CONFIG_DEBUG_FS) += debugfs.o`
- `obj-$(CONFIG_RAS_CEC) += cec.o`
- `obj-$(CONFIG_RAS_FMPM) += amd/fmpm.o`
- `obj-y += amd/atl/`

## Control Flow
- There is no runtime flow; kbuild uses these assignments to select objects.
- The AMD ATL directory is visited unconditionally, while its own Makefile gates objects on `CONFIG_AMD_ATL`.

## Dependencies
- Consumes symbols from `drivers/ras/Kconfig` and architecture RAS Kconfig.
- The `amd/atl/` subdirectory depends on its own Kconfig and source files.

## Integration Points
- Connects top-level RAS, debugfs, corrected-error collector, FMPM, and AMD ATL code into the kernel build.
- Enables AMD ATL to be configured independently within its subdirectory.

## Risks
- Unconditional descent into `amd/atl/` relies on that subdirectory Makefile to avoid unwanted builds.
- Debugfs object selection is global `CONFIG_DEBUG_FS`, not additionally gated by `CONFIG_RAS` in this Makefile.

## Test/Build Signals
- Build configurations should confirm expected object inclusion for `CONFIG_RAS`, `CONFIG_DEBUG_FS`, `CONFIG_RAS_CEC`, `CONFIG_RAS_FMPM`, and `CONFIG_AMD_ATL`.
