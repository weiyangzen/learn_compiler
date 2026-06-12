# Research: sources/linux/arch/arm/mach-mmp/Kconfig

## Purpose
This Kconfig file defines the machine-family enablement and SoC or board selection symbols for `mach-mmp`. It controls which platform code becomes reachable in ARM builds and documents architectural dependencies for this subset.

## Important APIs/Data Structures
- Configuration symbols: `menuconfig ARCH_MMP`, `config MACH_MMP_DT`, `config MACH_MMP2_DT`, `config MACH_MMP3_DT`, `config CPU_PXA168`, `config CPU_PXA910`, `config CPU_MMP2`

## Control Flow
There is no runtime control flow. The file is parsed by Kconfig, which exposes menu options and propagates dependency decisions into generated configuration symbols used elsewhere in the build.

## Dependencies
The file has no explicit include dependencies of its own, so its main dependencies are the Kconfig and Kbuild infrastructure that consumes it.

## Integration Points
Selection is gated by `ARCH_MMP`, `MACH_MMP_DT`, `MACH_MMP2_DT`, `MACH_MMP3_DT`, `CPU_PXA168`, `CPU_PXA910`.

## Risks
The main risks are mis-specified dependencies or defaults that silently compile the wrong machine support, exclude required subsystems, or create configurations that only fail later at link or boot time.

## Test/Build Signals
- Build signal: visibility in `menuconfig` and generated `.config` symbols for this machine family
