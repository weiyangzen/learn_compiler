# Research: sources/linux/drivers/net/ethernet/mellanox/mlxbf_gige/Kconfig

## Purpose
This Kconfig entry exposes the Mellanox/NVIDIA BlueField Gigabit Ethernet driver as `CONFIG_MLXBF_GIGE`. It controls whether the platform network driver and its MDIO/ethtool/RX/TX/interrupt pieces are built.

## Important APIs And Data Structures
- `config MLXBF_GIGE` defines the selectable build symbol.
- The option is tristate, enabling built-in, module, or disabled builds.
- Dependencies select the Linux network device stack and PHYLIB-facing pieces used by the driver source files.
- The prompt and help text identify the BlueField Gigabit Ethernet device support.

## Control Flow
Kconfig does not execute runtime logic. During configuration, selecting `MLXBF_GIGE` causes the directory Makefile to build `mlxbf_gige.o` from the listed object files. Disabled selection omits the driver entirely.

## Dependencies
- Kernel networking support and PHY support are required by the C sources.
- Platform/ACPI device probing is used by the main driver, though this file only expresses the build-time constraints.
- The Makefile in the same directory consumes `CONFIG_MLXBF_GIGE`.

## Integration Points
- Parent Mellanox Ethernet Kconfig includes this file to make the driver visible under Mellanox devices.
- Distribution and board defconfigs use this option to include BlueField OOB GigE support.
- Module builds produce the object governed by the same symbol.

## Risks
- Missing dependencies here can allow invalid build combinations where the source references PHY, netdev, or platform APIs unavailable in the config.
- Overly broad dependencies can hide the driver from valid BlueField configurations.
- Help text that does not track hardware support can mislead users selecting board support.

## Test/Build Signals
- Build signals are `CONFIG_MLXBF_GIGE=y`, `m`, and `n` matrix builds.
- `make menuconfig` visibility confirms prompt integration.
- Module build should produce the BlueField GigE module when the symbol is set to `m`.
