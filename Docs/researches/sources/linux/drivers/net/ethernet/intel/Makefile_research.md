# Research: sources/linux/drivers/net/ethernet/intel/Makefile

## Purpose
This Makefile maps Intel Ethernet Kconfig symbols to the objects and subdirectories built by Kbuild. It is the build-time composition point for Intel Ethernet drivers and shared Intel support libraries.

## Important APIs/Data Structures
- `obj-$(CONFIG_LIBETH) += libeth/` builds the shared `libeth` directory when its Kconfig symbol is enabled.
- `obj-y += libie/` always descends into the `libie` directory from the Intel Ethernet Makefile, leaving that subdirectory's own Makefile/Kconfig to decide which objects are emitted.
- Driver build mappings are `CONFIG_E100` to `e100.o`, `CONFIG_E1000` to `e1000/`, `CONFIG_E1000E` to `e1000e/`, `CONFIG_IGB` to `igb/`, `CONFIG_IGC` to `igc/`, `CONFIG_IGBVF` to `igbvf/`, `CONFIG_IXGBE` to `ixgbe/`, `CONFIG_IXGBEVF` to `ixgbevf/`, `CONFIG_I40E` to `i40e/`, `CONFIG_IAVF` to `iavf/`, `CONFIG_FM10K` to `fm10k/`, `CONFIG_ICE` to `ice/`, and `CONFIG_IDPF` to `idpf/`.
- The only single-object driver listed here is `e100.o`; the rest are subdirectory builds.

## Control Flow
- There is no runtime control flow.
- During Kbuild traversal, each `obj-$(CONFIG_...)` line expands to `obj-y`, `obj-m`, or empty depending on the selected Kconfig value.
- Subdirectory entries delegate detailed object selection to the driver's local Makefile.
- The unconditional `obj-y += libie/` means the build system visits `libie/` even when no top-level driver symbol directly selects objects from this file.

## Dependencies
- The Makefile depends on the Intel Kconfig symbols being defined by `drivers/net/ethernet/intel/Kconfig` and sourced sub-Kconfigs.
- It depends on each referenced object or subdirectory existing with a valid local Kbuild file.
- `CONFIG_IAVF` is populated indirectly through the visible `I40EVF` Kconfig option, so the Makefile intentionally uses `CONFIG_IAVF` for the `iavf/` directory.
- Shared library directories depend on their own Kconfig and Makefile logic to avoid emitting inappropriate objects.

## Integration Points
- Parent networking Makefiles include this directory when Intel Ethernet support is traversed.
- This file is paired with `drivers/net/ethernet/intel/Kconfig`; symbol names must match between the configuration and build layers.
- Each subdirectory entry integrates a driver-specific Kbuild subtree into the final kernel or module build.
- Module names advertised in Kconfig help text are realized through these object or directory selections.

## Risks
- A mismatch between Kconfig symbols and Makefile entries can produce selectable drivers that do not build, or build paths without visible configuration.
- The unconditional `libie/` traversal is intentional for shared-library composition, but it means errors in that subdirectory can affect builds even when only unrelated Intel symbols are enabled.
- Renaming driver symbols or directories requires coordinated edits across this Makefile, Kconfig, documentation, and subdirectory Makefiles.
- The `I40EVF` to `IAVF` migration path is sensitive: this Makefile must continue to build `iavf/` from `CONFIG_IAVF`, not the older visible symbol directly.

## Test/Build Signals
- Build tests should enable each listed Kconfig symbol as built-in and as module where valid, confirming the expected object or subdirectory is included.
- `make M=drivers/net/ethernet/intel` style module builds can catch missing subdirectory Makefiles or stale object names.
- Randconfig and allmodconfig coverage should confirm that `libeth/`, `libie/`, and each driver directory compose cleanly with the selected symbols.
