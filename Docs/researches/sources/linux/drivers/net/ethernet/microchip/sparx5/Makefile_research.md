# Research: sources/linux/drivers/net/ethernet/microchip/sparx5/Makefile

## Purpose
This Makefile assembles the Sparx5 switch driver object from common source files and optional feature-specific objects. It also adds include paths for the shared Microchip VCAP and FDMA helper directories.

## Important APIs/Data Structures
- `obj-$(CONFIG_SPARX5_SWITCH) += sparx5-switch.o` defines the driver module/built-in target.
- `sparx5-switch-y` lists the common object files always linked into the driver when the base config is enabled.
- `sparx5-switch-$(CONFIG_SPARX5_DCB)`, `sparx5-switch-$(CONFIG_DEBUG_FS)`, and `sparx5-switch-$(CONFIG_LAN969X_SWITCH)` add optional objects.
- `ccflags-y` provides include paths for `drivers/net/ethernet/microchip/vcap` and `drivers/net/ethernet/microchip/fdma`.

## Control Flow
Kbuild evaluates the base `SPARX5_SWITCH` symbol and builds `sparx5-switch.o` from the common object list. Feature symbols append DCB, VCAP debugfs, and LAN969x-specific objects. The include paths apply while compiling this directory's objects.

## Dependencies
- Kconfig symbols from `sparx5/Kconfig` and global `CONFIG_DEBUG_FS`.
- All listed source files must export or consume symbols consistently inside one linked object.
- Shared VCAP and FDMA headers must be reachable through the added include flags.

## Integration Points
- LAN969x objects provide `lan969x_desc`, generated register arrays, VCAP metadata, RGMII, calendar, and FDMA hooks used by the common Sparx5 code.
- DCB support is isolated to `sparx5_dcb.o` but links into the same driver object when enabled.
- Debugfs VCAP support is only linked when kernel debugfs is enabled.

## Risks
- Adding a source file without updating the correct conditional object list can cause unresolved symbols or dead feature code.
- LAN969x-specific code is linked into the common driver object, so symbol names must avoid collisions with base Sparx5 equivalents.
- Include path dependencies can mask missing local includes; moving files may break builds if paths are not updated.

## Test/Build Signals
- Build the base driver with and without `CONFIG_SPARX5_DCB`, `CONFIG_DEBUG_FS`, and `CONFIG_LAN969X_SWITCH`.
- Linker errors are strong signals for missing object list entries or mismatched extern declarations.
- `make M=drivers/net/ethernet/microchip/sparx5` in a kernel tree should compile all selected combinations.
