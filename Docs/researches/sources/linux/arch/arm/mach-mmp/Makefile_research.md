# Research: sources/linux/arch/arm/mach-mmp/Makefile

## Purpose
This Makefile wires `mach-mmp` machine sources into the ARM build based on configuration symbols. Its main purpose is to express which objects are unconditional, which are tied to `CONFIG_SMP` or `CONFIG_PM`, and which board files are only compiled for specific machine options.

## Important APIs/Data Structures
- Build rules: `obj-y				+= common.o time.o`; `obj-$(CONFIG_MACH_MMP3_DT)	+= platsmp.o`; `obj-$(CONFIG_MACH_MMP_DT)	+= mmp-dt.o`; `obj-$(CONFIG_MACH_MMP2_DT)	+= mmp2-dt.o`; `obj-$(CONFIG_MACH_MMP3_DT)	+= mmp3.o`

## Control Flow
There is no runtime control flow. Kbuild evaluates the object lists and conditionals, then either compiles or omits the referenced implementation files.

## Dependencies
The file has no explicit include dependencies of its own, so its main dependencies are the Kconfig and Kbuild infrastructure that consumes it.

## Integration Points
Compilation is controlled by object rules such as `obj-y				+= common.o time.o`, `obj-$(CONFIG_MACH_MMP3_DT)	+= platsmp.o`, `obj-$(CONFIG_MACH_MMP_DT)	+= mmp-dt.o`, `obj-$(CONFIG_MACH_MMP2_DT)	+= mmp2-dt.o`, `obj-$(CONFIG_MACH_MMP3_DT)	+= mmp3.o`.

## Risks
The main risks are incorrect object gating, stale filenames, or missing feature conditionals that produce link failures or omit required runtime support such as SMP or suspend code.

## Test/Build Signals
- Build signal: Kbuild should include exactly the expected objects when the related config symbols are enabled
