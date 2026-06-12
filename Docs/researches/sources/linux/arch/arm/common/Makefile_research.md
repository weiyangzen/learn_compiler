# Research: sources/linux/arch/arm/common/Makefile

## Purpose
This makefile controls which common ARM support objects are compiled into the kernel. It is the build-time linkage point between ARM config symbols and implementation files in `arch/arm/common`.

## Important APIs/Data Structures
The key Kbuild interfaces are `obj-y += firmware.o`, conditional `obj-$(CONFIG_...) += ...` lines, and the special `CFLAGS_REMOVE_mcpm_entry.o = -pg`. The file also groups multi-object features such as `CONFIG_MCPM`.

## Control Flow
Kbuild always builds `firmware.o`, conditionally includes feature-specific objects based on Kconfig, and removes `-pg` profiling instrumentation from `mcpm_entry.o`. The resulting object list is linked into the ARM architecture code.

## Dependencies
It depends on the config symbols defined in local and parent Kconfig files and on each listed source file existing. The `mcpm` objects and `bL_switcher` code also rely on broader ARM power-management infrastructure outside this directory.

## Integration Points
This makefile bridges the ARM configuration layer and the common helper implementations such as firmware ops, Krait L2 accessors, LoCoMo support, MCPM, and big.LITTLE switching. It is the single local place where those features become build artifacts.

## Risks
Always building `firmware.o` implies it must remain tiny and dependency-light. The special removal of `-pg` from `mcpm_entry.o` is easy to miss during maintenance and could regress low-level entry code if changed unintentionally.

## Test/Build Signals
Config-driven build coverage is the main signal: enabling each symbol should add the expected object without link failures. Any regression in the `mcpm` or `bL_switcher` objects usually surfaces in ARM defconfig or multiplatform build jobs.
