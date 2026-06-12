# Research: sources/linux/drivers/soc/canaan/Makefile

## Purpose
Connects the Canaan SoC sysctl driver to Kbuild.

## Important APIs/Data Structures
The only build rule maps `CONFIG_SOC_K210_SYSCTL` to `k210-sysctl.o`.

## Control Flow
Kbuild includes the object when the Kconfig option is enabled.

## Dependencies
Depends on `SOC_K210_SYSCTL`, which already encodes the RISC-V K210 and clock/syscon prerequisites.

## Integration Points
This file is the directory-level bridge between Kconfig selection and the K210 system controller implementation.

## Risks
No runtime risk. Build risk is limited to stale object names if the source file is renamed.

## Test/Build Signals
`make` with `CONFIG_SOC_K210_SYSCTL=y` should compile and link `k210-sysctl.o`.
