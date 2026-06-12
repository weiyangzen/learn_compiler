# Research: sources/linux/arch/riscv/Kconfig.socs

## Purpose
This menu describes the supported RISC-V SoC families and boards at the architecture-configuration level.

## Important APIs/data structures
It defines SoC/platform booleans such as `ARCH_ANDES`, `ARCH_ANLOGIC`, `ARCH_ESWIN`, `ARCH_MICROCHIP`, `ARCH_RENESAS`, `ARCH_SIFIVE`, `ARCH_SOPHGO`, `ARCH_SPACEMIT`, `SOC_STARFIVE`, `ARCH_SUNXI`, `ARCH_TENSTORRENT`, `ARCH_THEAD`, `ARCH_VIRT`, `ARCH_CANAAN`, and `SOC_CANAAN_K210`. Many symbols also select supporting subsystems like `PINCTRL`, `RESET_CONTROLLER`, `PM_GENERIC_DOMAINS`, `RISCV_SBI_CPUIDLE`, or vendor errata.

## Control flow
Configuration control flow is straightforward: each SoC symbol becomes available when its dependencies are satisfied, and selecting it may in turn auto-enable support infrastructure or errata groups.

## Dependencies
The file depends on general architecture symbols such as `MMU`, `PM`, `CPU_IDLE`, and `RISCV_SBI`, plus subsystem Kconfig symbols referenced by `select`.

## Integration points
These symbols drive DTB inclusion in the boot DTS Makefiles, gate vendor errata, and influence which drivers or platform helpers are compiled into the RISC-V kernel.

## Risks
Because these options use `select`, enabling a platform can pull in significant side effects. A wrong select can make unrelated configurations nonportable or force subsystems that a platform does not actually support.

## Test/build signals
Signals include correct visibility in `menuconfig`, DTBs appearing only for enabled SoCs, and defconfigs for specific boards resolving into coherent dependency sets.
