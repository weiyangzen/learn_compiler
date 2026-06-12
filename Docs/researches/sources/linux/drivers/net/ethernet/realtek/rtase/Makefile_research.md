# Research: sources/linux/drivers/net/ethernet/realtek/rtase/Makefile

## Purpose

This Makefile declares how the Realtek Automotive Switch Ethernet PCIe driver is built by Kbuild. It is intentionally minimal: when `CONFIG_RTASE` is enabled, it builds the `rtase` module or built-in object from `rtase_main.o`.

## Important APIs/Data Structures

- `obj-$(CONFIG_RTASE) += rtase.o` is the Kbuild selector. It adds `rtase.o` to the build only when the kernel configuration enables `CONFIG_RTASE`.
- `rtase-objs := rtase_main.o` declares that the composite `rtase.o` target is currently made from the single implementation object `rtase_main.o`.
- The SPDX line marks the file as dual licensed under GPL-2.0 or BSD-3-Clause.

## Control Flow

There is no runtime control flow in this file. Build control flows through Kbuild: configuration expands `obj-$(CONFIG_RTASE)`, Kbuild sees `rtase.o` as a composite object, compiles `rtase_main.c` to `rtase_main.o`, and links it into `rtase.o`.

## Dependencies

- Depends on the kernel Kbuild system and a configuration symbol named `CONFIG_RTASE`.
- Depends on a sibling `rtase_main.c` source file producing `rtase_main.o`.
- The generated object is expected to use declarations from local headers such as `rtase.h`, but this Makefile itself only names the implementation object.

## Integration Points

- Integrates the `rtase` driver directory into the parent kernel build through the `obj-*` mechanism.
- The `CONFIG_RTASE` symbol must be defined by Kconfig outside this file.
- If additional source files are added to the driver, they should be appended to `rtase-objs` so they become part of the composite object.

## Risks

- If `CONFIG_RTASE` is not wired in Kconfig, this Makefile will never include the driver in a build.
- If `rtase_main.c` is renamed, split, or removed without updating `rtase-objs`, the build will fail.
- Since only `rtase_main.o` is listed, any future helper `.c` files in the directory will be ignored until explicitly added.
- The dual-license header is visible build metadata; changing it could affect downstream distribution assumptions.

## Test/Build Signals

- `CONFIG_RTASE=y` should link `rtase.o` into the built-in kernel image path.
- `CONFIG_RTASE=m` should produce a loadable `rtase.ko` module.
- `CONFIG_RTASE=n` should skip this directory's driver object.
- A successful build proves Kbuild can find `rtase_main.c`, compile it, and link the composite object named by this Makefile.
