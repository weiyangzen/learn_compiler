# Research: sources/linux/drivers/vdpa/solidrun/Makefile

## Purpose
This Makefile defines the composite build for the SolidRun SNET vDPA driver.

## Important APIs/Data Structures
It builds `snet_vdpa.o` when `CONFIG_SNET_VDPA` is enabled. The composite object always includes `snet_main.o` and `snet_ctrl.o`; `snet_hwmon.o` is added only when `CONFIG_HWMON` is enabled.

## Control Flow
There is no runtime control flow. Kbuild resolves the object list at build time based on `CONFIG_SNET_VDPA` and `CONFIG_HWMON`.

## Dependencies
The Makefile depends on Kbuild composite-object syntax and the Kconfig symbols for SNET vDPA and hwmon. Source-level dependencies include PCI, vDPA, virtio, and optionally hwmon APIs.

## Integration Points
The final object links the PCI/vDPA driver, DPU control-plane protocol, and optional hardware-monitoring support into one SNET driver module.

## Risks
Conditional inclusion means `snet_hwmon.c` APIs must be protected by `CONFIG_HWMON` checks in source, which `snet_vdpa.h` and `snet_main.c` do. Incorrect object lists would cause missing symbols or unused code.

## Test/Build Signals
Build signals are successful generation of `snet_vdpa.o`/module with `CONFIG_SNET_VDPA`, and inclusion of hwmon support only when `CONFIG_HWMON` is enabled.
