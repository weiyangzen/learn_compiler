# Research: sources/linux/drivers/pinctrl/sunxi/Makefile

## Purpose
This Makefile wires the Sunxi pinctrl common code and per-SoC drivers into the kernel build. It is the build-side companion to the Sunxi Kconfig file.

## Important APIs/Data Structures
The core objects `pinctrl-sunxi.o` and `pinctrl-sunxi-dt.o` are always added with `obj-y` when the directory is built. Each SoC driver object is conditionally added with `obj-$(CONFIG_PINCTRL_...)`, for example `pinctrl-sun20i-d1.o`, `pinctrl-sun50i-a100.o`, `pinctrl-sun50i-h616-r.o`, and `pinctrl-sun55i-a523-r.o`.

## Control Flow
Kbuild expands each `obj-$(CONFIG_...)` assignment according to the resolved configuration value. Enabled built-in symbols add objects to the built-in link; enabled module symbols would add module objects, although many Sunxi symbols are booleans and most listed drivers use built-in registration.

## Dependencies
The Makefile depends on Kconfig symbols from `sources/linux/drivers/pinctrl/sunxi/Kconfig` and on object files existing with names matching the assignments. The unconditional core entries assume this directory is only reached when Sunxi pinctrl support is relevant.

## Integration Points
This file integrates the shared Sunxi implementation with all listed SoC data drivers. It is the point where a Kconfig choice such as `CONFIG_PINCTRL_SUN50I_H6_R` turns into compilation of `pinctrl-sun50i-h6-r.o`, enabling the platform driver's device-tree compatible match at runtime.

## Risks
A missing or misspelled object mapping leaves a valid Kconfig option with no driver code. Conversely, an object listed without a matching source file breaks the build. Because the common core is unconditional within the directory, directory-level inclusion must remain aligned with Kconfig gating.

## Test/Build Signals
Build validation is straightforward: enabled symbols should produce the corresponding `.o` files, and disabled symbols should not. Adding or renaming a SoC driver should update both this Makefile and Kconfig, then pass a kernel build that includes the Sunxi pinctrl directory.
