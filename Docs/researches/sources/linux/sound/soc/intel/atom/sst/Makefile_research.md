# Research: sources/linux/sound/soc/intel/atom/sst/Makefile

## Purpose
This Makefile defines the build composition for the Intel Atom SST core, PCI enumeration driver, and ACPI enumeration driver.

## Important APIs/Data Structures
- `snd-intel-sst-core-y` groups `sst.o`, `sst_ipc.o`, `sst_stream.o`, `sst_drv_interface.o`, `sst_loader.o`, and `sst_pvt.o`.
- `snd-intel-sst-pci-y` contains `sst_pci.o`.
- `snd-intel-sst-acpi-y` contains `sst_acpi.o`.
- Kconfig-controlled objects are `snd-intel-sst-core.o`, `snd-intel-sst-pci.o`, and `snd-intel-sst-acpi.o`.

## Control Flow
Build flow is controlled by kernel Kbuild. Enabling the core config builds the shared SST implementation; enabling PCI or ACPI configs builds the corresponding bus front end.

## Dependencies
The Makefile depends on Kconfig symbols `CONFIG_SND_SST_ATOM_HIFI2_PLATFORM`, `CONFIG_SND_SST_ATOM_HIFI2_PLATFORM_PCI`, and `CONFIG_SND_SST_ATOM_HIFI2_PLATFORM_ACPI`. Source-level dependencies are split so both bus drivers share the same core object.

## Integration Points
The platform PCM/control files outside this directory consume the core registration interface built here. `sst_pci.o` and `sst_acpi.o` call into the core object to allocate/init/cleanup `intel_sst_drv`.

## Risks
If a bus frontend is built without the core symbol, link failures or missing runtime registration would occur; the Kconfig dependency graph must prevent that. Object grouping means changes in shared core files affect both PCI and ACPI paths.

## Test/Build Signals
The primary signal is a successful kernel build for each relevant Kconfig combination. Link errors around `sst_context_init`, `sst_register`, or `intel_sst_pm` indicate Makefile/Kconfig dependency problems.
