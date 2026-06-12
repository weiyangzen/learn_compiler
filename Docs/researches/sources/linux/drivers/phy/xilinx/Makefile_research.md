# Research: sources/linux/drivers/phy/xilinx/Makefile

## Purpose
This Makefile connects the Xilinx PHY Kconfig symbol to the object file built by kbuild.

## Important APIs and Data Structures
The file contains one kbuild assignment: `obj-$(CONFIG_PHY_XILINX_ZYNQMP) += phy-zynqmp.o`. The variable expansion is the kbuild interface for conditional object inclusion.

## Control Flow
During kernel build, kbuild expands `obj-y` or `obj-m` entries depending on `CONFIG_PHY_XILINX_ZYNQMP`. If disabled, no Xilinx PHY object is built from this directory. If built in or as a module, `phy-zynqmp.c` is compiled into the corresponding object.

## Dependencies
The Makefile depends on `CONFIG_PHY_XILINX_ZYNQMP` being defined by the adjacent Kconfig file and on `phy-zynqmp.c` existing in the same directory.

## Integration Points
This file integrates the ZynqMP GT driver with the kernel's recursive build system through the parent PHY Makefile that descends into the Xilinx directory.

## Risks
Because there is only one object, symbol/object mismatch is the primary risk. Renaming the C file or Kconfig symbol without updating this line would silently drop the driver or break the build.

## Test and Build Signals
With `CONFIG_PHY_XILINX_ZYNQMP=y`, `phy-zynqmp.o` should appear in built-in objects. With `CONFIG_PHY_XILINX_ZYNQMP=m`, a corresponding module should be produced. With the option unset, no object should be compiled from this line.
