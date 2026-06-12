# Research: sources/linux/arch/arm/mach-omap1/Makefile

## Purpose
This Makefile wires `mach-omap1` machine sources into the ARM build based on configuration symbols. Its main purpose is to express which objects are unconditional, which are tied to `CONFIG_SMP` or `CONFIG_PM`, and which board files are only compiled for specific machine options.

## Important APIs/Data Structures
- Build rules: `obj-y := io.o id.o sram-init.o sram.o time.o irq.o mux.o flash.o \`; `obj-y += clock.o clock_data.o opp_data.o reset.o pm_bus.o timer.o`; `obj-y += mcbsp.o`; `obj-$(CONFIG_OMAP_32K_TIMER)	+= timer32k.o`; `obj-$(CONFIG_ARCH_OMAP16XX) += ocpi.o`; `obj-$(CONFIG_PM) += pm.o sleep.o`

## Control Flow
There is no runtime control flow. Kbuild evaluates the object lists and conditionals, then either compiles or omits the referenced implementation files.

## Dependencies
The file has no explicit include dependencies of its own, so its main dependencies are the Kconfig and Kbuild infrastructure that consumes it.

## Integration Points
Compilation is controlled by object rules such as `obj-y := io.o id.o sram-init.o sram.o time.o irq.o mux.o flash.o \`, `obj-y += clock.o clock_data.o opp_data.o reset.o pm_bus.o timer.o`, `obj-y += mcbsp.o`, `obj-$(CONFIG_OMAP_32K_TIMER)	+= timer32k.o`, `obj-$(CONFIG_ARCH_OMAP16XX) += ocpi.o`.

## Risks
The main risks are incorrect object gating, stale filenames, or missing feature conditionals that produce link failures or omit required runtime support such as SMP or suspend code.

## Test/Build Signals
- Build signal: Kbuild should include exactly the expected objects when the related config symbols are enabled
