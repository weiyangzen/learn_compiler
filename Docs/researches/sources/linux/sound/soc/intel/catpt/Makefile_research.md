# Research: sources/linux/sound/soc/intel/catpt/Makefile

## Purpose
This Makefile builds the Intel CATPT ASoC driver object from its component source files and wires it into the kernel build when `CONFIG_SND_SOC_INTEL_CATPT` is enabled.

## Important APIs and Data Structures
The build target `snd-soc-catpt-y` aggregates `device.o`, `dsp.o`, `loader.o`, `ipc.o`, `messages.o`, `pcm.o`, and `sysfs.o`. `CFLAGS_device.o := -I$(src)` ensures trace header lookup works for `define_trace.h`. `obj-$(CONFIG_SND_SOC_INTEL_CATPT)` selects the final module/built-in object.

## Control Flow
Kbuild evaluates the object list, applies the per-object include path to `device.o`, and links the listed objects into `snd-soc-catpt.o` when the config symbol is enabled.

## Dependencies
It depends on the Linux Kbuild system and the source files listed in the same directory. The trace include flag assumes trace headers are relative to `$(src)`.

## Integration Points
The Makefile integrates CATPT with the wider kernel sound build through the `CONFIG_SND_SOC_INTEL_CATPT` symbol. The generated object participates as a normal ASoC Intel driver.

## Risks
Adding CATPT source files without updating `snd-soc-catpt-y` will omit code from the final object. Removing or moving trace headers without updating `CFLAGS_device.o` can break `define_trace.h` inclusion.

## Test and Build Signals
The main signal is a successful kernel/module build with `CONFIG_SND_SOC_INTEL_CATPT=y` or `m`. Object-level failures will usually appear as missing symbols or trace include errors during compilation/linking.
