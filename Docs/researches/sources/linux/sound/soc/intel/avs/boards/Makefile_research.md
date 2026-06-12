# Research: sources/linux/sound/soc/intel/avs/boards/Makefile

## Purpose
Maps AVS machine-driver Kconfig symbols to Linux build objects.

## Important APIs/data structures
Each `snd-soc-avs-*-y := *.o` aggregate names one board source object. Each `obj-$(CONFIG_SND_SOC_INTEL_AVS_MACH_*) += snd-soc-avs-*.o` line connects a Kconfig tristate to the module or built-in target.

## Control flow
Kbuild evaluates the `obj-*` assignments according to the selected Kconfig values and compiles the corresponding source files as standalone machine-driver modules or built-in objects.

## Dependencies
Depends on the symbol definitions in `boards/Kconfig` and the source files in the same directory. It assumes object names match module/platform-driver expectations used by runtime board selection.

## Integration points
Integrates with `board_selection.c`, which creates platform devices whose names match the platform drivers compiled from these objects. It also integrates with kernel module autoload through `MODULE_DEVICE_TABLE(platform, ...)` in each board file.

## Risks
A mismatch between Kconfig symbol, object name, source filename, or platform-driver name can leave detected hardware unbound. Missing an object line for a new board is a common integration failure.

## Test/build signals
Build signals are Kbuild object selection and module creation. Runtime signals appear only if the resulting module binds to the platform device created by the AVS core.
