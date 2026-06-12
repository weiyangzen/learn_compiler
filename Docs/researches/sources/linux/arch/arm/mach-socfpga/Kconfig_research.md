# Research: sources/linux/arch/arm/mach-socfpga/Kconfig

## Purpose
This Kconfig file defines the Altera/Intel SoCFPGA ARM platform family and the optional suspend-to-RAM support flag for it. It also selects the core ARM and peripheral subsystems that the machine code in this directory assumes are present.

## Important APIs/Data Structures
The main interfaces are `menuconfig ARCH_INTEL_SOCFPGA` and `config SOCFPGA_SUSPEND`. The architecture entry selects reset-controller support, AMBA, GIC, PL310/L2X0 support, timer, GPIO, SCU/TWD, and multiple ARM errata workarounds.

## Control Flow
Kconfig resolution is the only control flow here. Enabling `ARCH_INTEL_SOCFPGA` makes the directory relevant at build time, and `SOCFPGA_SUSPEND` controls whether `pm.c` and `self-refresh.S` are linked.

## Dependencies
It depends on the ARM multi-platform Kconfig tree and on all selected generic subsystems existing in the configured kernel. The suspend option is nested under `if ARCH_INTEL_SOCFPGA`.

## Integration Points
The file integrates with `mach-socfpga/Makefile`, which consumes `CONFIG_SMP`, `CONFIG_SOCFPGA_SUSPEND`, and EDAC-related config symbols to build the correct object set. Runtime code for ECC, SMP, restart, and suspend all relies on the baseline selections made here.

## Risks
If a required generic subsystem is not selected, downstream code may compile partially but fail at link or runtime. The errata selections are also platform policy, so changing them requires careful hardware review.

## Test/Build Signals
Build signals include correct Kconfig visibility and successful compilation of the selected object set. Runtime validation is indirect through the machine code that assumes GIC, SCU, reset-controller, and timer support are available.
