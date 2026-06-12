# Research: sources/linux/drivers/net/ethernet/huawei/Makefile

## Purpose
`huawei/Makefile` connects Huawei Ethernet driver configuration symbols to subdirectory builds.

## Important APIs/data structures
The file contains two kbuild assignments: `obj-$(CONFIG_HINIC) += hinic/` and `obj-$(CONFIG_HINIC3) += hinic3/`. These entries direct kbuild into the selected driver subdirectories.

## Control flow
During kernel build, kbuild expands each `obj-*` assignment according to the generated configuration. If `CONFIG_HINIC` is enabled as built-in or module, the `hinic/` subdirectory is visited. If `CONFIG_HINIC3` is enabled, the `hinic3/` subdirectory is visited.

## Dependencies
The Makefile depends on Kconfig symbols from the Huawei child Kconfigs and on the existence of `hinic/` and `hinic3/` subdirectory Makefiles.

## Integration points
This file is the build bridge between the top-level Ethernet vendor tree and each Huawei driver implementation. `CONFIG_HINIC` leads to the object list in `huawei/hinic/Makefile`.

## Risks
Build selection is all-or-nothing per subdirectory. Renaming Kconfig symbols or directories without updating this file would silently omit a driver from builds. There is no per-object control at this level.

## Test/build signals
With `CONFIG_HINIC=m` or `y`, kbuild should descend into `drivers/net/ethernet/huawei/hinic/`. With `CONFIG_HINIC3` enabled, it should descend into `hinic3/`. A missing subdirectory or Makefile would fail during build.
