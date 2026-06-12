# Research: sources/linux/drivers/soc/canaan/Kconfig

## Purpose
Adds the Kconfig option for the Canaan Kendryte K210 system controller driver.

## Important APIs/Data Structures
Defines `SOC_K210_SYSCTL` as a boolean option. It depends on RISC-V K210 OF systems and `COMMON_CLK_K210`, defaults to `SOC_CANAAN_K210`, and selects `PM` plus `MFD_SYSCON`.

## Control Flow
Kconfig enables or disables compilation of the sysctl driver through the matching Makefile entry.

## Dependencies
The option is constrained to `RISCV`, `SOC_CANAAN_K210`, `OF`, and the K210 clock driver. It also ensures power-management and syscon infrastructure are present.

## Integration Points
Controls inclusion of `k210-sysctl.o`, which provides early clock setup and platform child population.

## Risks
Incorrect dependencies could allow building the driver without the clock/syscon framework it needs, or omit it on K210 systems that require early PLL setup.

## Test/Build Signals
K210 defconfig should enable this option by default. Build output should include `drivers/soc/canaan/k210-sysctl.o` when selected.
