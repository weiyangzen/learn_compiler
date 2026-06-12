# Research: sources/linux/drivers/net/ethernet/mellanox/mlxsw/Kconfig

## Purpose
`mlxsw/Kconfig` defines build options for the Mellanox Spectrum switch driver family, including the core library, optional hwmon/thermal support, PCI and I2C transports, Spectrum ASIC support, DCB support, and a minimal driver mode.

## Important APIs And Data Structures
- `CONFIG_MLXSW_CORE` builds the shared switch core.
- Optional symbols include `MLXSW_CORE_HWMON`, `MLXSW_CORE_THERMAL`, `MLXSW_PCI`, `MLXSW_I2C`, `MLXSW_SPECTRUM`, `MLXSW_SPECTRUM_DCB`, and `MLXSW_MINIMAL`.
- Dependencies and selects pull in devlink, switchdev-related networking facilities, hardware monitoring, thermal, PCI, I2C, and DCB pieces as appropriate.
- Help text describes each driver layer or transport.

## Control Flow
Kconfig selection controls which objects the sibling Makefile builds. Core support is selected or depended upon by transport and ASIC-specific options. Optional features add objects to the composite core or Spectrum driver only when their symbols are enabled.

## Dependencies
- Linux networking stack, devlink/switchdev infrastructure, PCI/I2C buses, hwmon, thermal, DCB, and related config symbols.
- `mlxsw/Makefile` consumes the symbols defined here.
- Source files throughout the mlxsw directory implement the selected components.

## Integration Points
- Distribution kernels and defconfigs use this file to choose switch ASIC support and transport combinations.
- The Makefile maps these symbols to core, PCI, I2C, Spectrum, DCB, and minimal objects.
- Header-only command definitions in `cmd.h` are compiled into selected mlxsw source users.

## Risks
- Missing selects/dependencies can break build combinations for optional hwmon, thermal, DCB, PCI, or I2C support.
- Incorrect option hierarchy can expose transport drivers without core support.
- Feature symbols influence object inclusion and runtime capabilities, so config regressions can remove user-visible switch features.

## Test/Build Signals
- Build matrix should cover core-only, PCI, I2C, Spectrum, Spectrum+DCB, minimal, hwmon, and thermal combinations.
- `make menuconfig` visibility and dependency prompts verify option relationships.
- Link failures point to missing object or dependency relationships between Kconfig and Makefile.
