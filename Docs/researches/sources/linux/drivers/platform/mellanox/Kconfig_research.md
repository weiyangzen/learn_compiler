# Research: sources/linux/drivers/platform/mellanox/Kconfig

## Purpose
This Kconfig file defines the Mellanox/Nvidia platform driver menu and individual platform support drivers for switches, line cards, BlueField SoCs, and register access.

## Important APIs/Data Structures
The main menu symbol is `MELLANOX_PLATFORM`. Driver symbols include `MLX_PLATFORM`, `MLXREG_DPU`, `MLXREG_HOTPLUG`, `MLXREG_IO`, `MLXREG_LC`, `MLXBF_TMFIFO`, `MLXBF_BOOTCTL`, `MLXBF_PMC`, and `NVSW_SN2201`.

## Control Flow
The menu is visible on X86, ARM, ARM64, or compile-test builds. Each symbol independently enables a platform driver and declares its subsystem dependencies and selected helper libraries such as regmap or watchdog/virtio dependencies where needed.

## Dependencies
Dependencies include combinations of ACPI, I2C, PCI, HWMON, ARM64, VIRTIO console/network, NET, and `REGMAP` or `REGMAP_I2C`. These dependencies mirror the hardware management interfaces used by each driver.

## Integration Points
The adjacent Makefile maps each symbol to a driver object. The menu covers data-center switch platforms, BlueField firmware/PMC/TMFIFO support, and SN2201 management hardware.

## Risks
This file only gates build inclusion, but selecting drivers with insufficient platform firmware or bus support would produce drivers that never bind. Several drivers expose sysfs or hardware monitoring surfaces and rely on accurate platform data in their source files.

## Test/Build Signals
Build validation should compile each symbol as module and built-in across supported architectures or compile-test. Kconfig validation should ensure architecture and subsystem dependencies hide unsupported options.
