# Research: sources/linux/drivers/phy/microchip/Kconfig

## Purpose
`Kconfig` declares the selectable Microchip PHY drivers in this directory: the Sparx5/LAN969X SerDes driver and the LAN966X SerDes muxing driver. It defines their build type, architecture/test dependencies, and generic PHY/syscon prerequisites.

## Important APIs and Data Structures
- `config PHY_SPARX5_SERDES` is a tristate option for the Microchip Sparx5 10G/25G SerDes PHY driver.
- `config PHY_LAN966X_SERDES` is a tristate option for the Microchip LAN966X SerDes driver.
- Both options `select GENERIC_PHY`, making them providers of the kernel generic PHY API.
- Dependency expressions constrain each driver to relevant SoC families or `COMPILE_TEST`, plus OF and memory-mapped I/O requirements where needed.

## Control Flow
- Kconfig evaluation exposes each symbol when its `depends on` clauses are satisfied.
- When selected as built-in or module, the symbol is consumed by the directory `Makefile` to include the matching object file.
- Help text communicates the hardware covered by each option.

## Dependencies
- `PHY_SPARX5_SERDES` depends on `ARCH_SPARX5 || ARCH_LAN969X || COMPILE_TEST`, `OF`, and `HAS_IOMEM`.
- `PHY_LAN966X_SERDES` depends on `SOC_LAN966 || MCHP_LAN966X_PCI || COMPILE_TEST`, `OF`, and `MFD_SYSCON`.
- Both select `GENERIC_PHY`.

## Integration Points
- The symbols are referenced by `sources/linux/drivers/phy/microchip/Makefile` to build `sparx5_serdes.o` and `lan966x_serdes.o`.
- Architecture and SoC symbols gate whether the options appear naturally for target hardware, while `COMPILE_TEST` enables broader build coverage.
- The selected drivers register generic PHY providers consumed by Ethernet or switch drivers.

## Risks
- Missing a dependency can produce compile failures in configurations enabled through `COMPILE_TEST`.
- Overly strict dependencies can hide useful compile coverage or prevent a valid platform from selecting the driver.
- The LAN966X option depends on `MFD_SYSCON`, matching its use of syscon-oriented infrastructure in the driver stack.

## Test and Build Signals
- `CONFIG_PHY_SPARX5_SERDES=y/m` should build `sparx5_serdes.o`.
- `CONFIG_PHY_LAN966X_SERDES=y/m` should build `lan966x_serdes.o`.
- Useful build tests include native architecture configs and `COMPILE_TEST` configs with OF and the listed dependencies enabled.
- Kconfig validation should confirm both options select `GENERIC_PHY` and that module/built-in choices propagate to the Makefile.
