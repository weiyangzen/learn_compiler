# Research: sources/linux/drivers/pmdomain/Kconfig

## Purpose
This top-level Kconfig file creates the PM Domains menu and includes architecture/vendor-specific PM-domain configuration files.

## Important APIs/Data Structures
The main Kconfig construct is `menu "PM Domains"` followed by `source` statements for actions, amlogic, apple, arm, bcm, imx, marvell, mediatek, qcom, renesas, rockchip, samsung, st, starfive, sunxi, tegra, thead, ti, and xilinx.

## Control Flow
Kconfig processing enters this menu and evaluates each sourced file in order. Individual submenus and symbols are defined in the included files; this file does not define a selectable symbol itself.

## Dependencies
It depends on the referenced Kconfig files existing at the kernel-relative paths under `drivers/pmdomain/`.

## Integration Points
The kernel drivers Kconfig hierarchy sources this file to expose PM-domain provider options. Subdirectory Makefiles then compile the corresponding objects based on selected symbols.

## Risks
Removing or renaming a source line hides an entire vendor PM-domain family from configuration. Adding a source path before its file exists breaks Kconfig parsing. Menu ordering affects how options are presented to users and defconfig maintainers.

## Test/Build Signals
Run Kconfig parsing with broad architecture and `COMPILE_TEST` configurations. `menuconfig` should show all vendor PM-domain submenus, and selected symbols should correspond to objects in the PM-domain Makefiles.
