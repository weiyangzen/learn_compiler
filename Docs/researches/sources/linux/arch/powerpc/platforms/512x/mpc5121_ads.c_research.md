# Research: sources/linux/arch/powerpc/platforms/512x/mpc5121_ads.c

## Purpose
This is the board file for the Freescale MPC5121 ADS platform. It binds the generic MPC512x setup code to ADS-specific early CPLD mapping, PCI discovery, and cascaded interrupt initialization.

## Important APIs/Data Structures
The key API is the `define_machine(mpc5121_ads)` descriptor. Board hooks call `mpc512x_init_early()`, `mpc512x_setup_arch()`, `mpc512x_init()`, `mpc512x_init_IRQ()`, `mpc512x_restart()`, and ADS CPLD helpers from `mpc5121_ads.h`.

## Control Flow
`mpc5121_ads_probe()` runs very early with the MMU off and only initializes generic early MPC512x state. `mpc5121_ads_setup_arch()` maps CPLD registers before delegating to shared arch setup. `mpc5121_ads_init_IRQ()` initializes the IPIC first and then chains the CPLD interrupt controller. `mpc5121_ads_setup_pci()` walks compatible PCI nodes and adds bridges when PCI is enabled.

## Dependencies
Depends on the generic 512x platform helpers, IPIC interrupt flow, Open Firmware node discovery, and the ADS CPLD support file.

## Integration Points
Integrates with `mpc5121_ads_cpld.c` for secondary interrupt handling and with the shared 512x platform file for clocks, device population, restart, and architecture setup.

## Risks
ADS boot depends on the CPLD register block being mapped early enough. PCI discovery is compile-time gated by `CONFIG_PCI`, so board behavior varies across configs.

## Test/Build Signals
Primary build signal is successful linkage of the machine descriptor and ADS CPLD symbols. Runtime signals are the board banner and successful IRQ/PIC bring-up on DTs compatible with `fsl,mpc5121ads`.
