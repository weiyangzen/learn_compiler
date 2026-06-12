# Research: sources/linux/drivers/net/ethernet/google/Makefile

## Purpose
`google/Makefile` connects the Google Ethernet vendor directory to the kernel build system. It delegates gVNIC compilation to the `gve/` subdirectory when `CONFIG_GVE` is enabled.

## Important APIs/Data Structures
- `obj-$(CONFIG_GVE) += gve/` is the only build rule.

## Control Flow
At build time, kbuild expands `obj-y` or `obj-m` based on `CONFIG_GVE`. If the option is disabled, the `gve/` directory is not descended into for object generation.

## Dependencies
- Kbuild object list semantics.
- `CONFIG_GVE` from `google/Kconfig`.
- The `google/gve/Makefile` subdirectory rule for the actual driver object list.

## Integration Points
- Parent Ethernet makefiles include this vendor makefile when the Google vendor directory is part of the kernel tree.
- The subdirectory produces the `gve` module or built-in object.

## Risks
- Any additional Google Ethernet drivers would need new object rules here.
- If `CONFIG_GVE` is renamed or split, this file must be updated or the driver will silently stop building.

## Test/Build Signals
- With `CONFIG_GVE=m`, kbuild should descend into `google/gve/` and produce `gve.ko`.
- With `CONFIG_GVE=n`, no gve objects should be built.
