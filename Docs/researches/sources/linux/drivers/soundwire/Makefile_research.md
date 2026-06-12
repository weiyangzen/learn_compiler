# Research: sources/linux/drivers/soundwire/Makefile

## Purpose
This Makefile maps SoundWire Kconfig symbols to the core bus module, optional helpers, and platform driver modules.

## Important APIs and Data Structures
- `soundwire-bus-y` composes the core SoundWire bus object from `bus_type.o`, `bus.o`, `master.o`, `slave.o`, discovery, stream, and sysfs objects.
- `soundwire-generic-allocation-objs` builds the generic bandwidth allocator.
- `soundwire-amd-y` combines `amd_init.o` and `amd_manager.o`.
- `soundwire-cadence-y` builds the Cadence helper module.
- `soundwire-intel-y` combines Intel-specific implementation files plus `dmi-quirks.o`.
- `soundwire-qcom-y` builds the Qualcomm master module.

## Control Flow
Object inclusion is controlled by Kconfig variables. `CONFIG_SOUNDWIRE` builds `soundwire-bus.o`. `CONFIG_DEBUG_FS` adds `debugfs.o` into the core bus module, and `CONFIG_IRQ_DOMAIN` adds `irq.o`. Platform-specific module composition follows the selected driver symbols.

## Dependencies
The Makefile depends on the Kconfig symbols declared in the same directory and on shared files not included in this work item, such as `master.c`, `slave.c`, `stream.c`, and platform-specific Intel/Qualcomm sources.

## Integration Points
The module names produced here are the integration boundary for kernel module loading: `soundwire-bus`, `soundwire-generic-allocation`, `soundwire-amd`, `soundwire-cadence`, `soundwire-intel`, and `soundwire-qcom`.

## Risks
- Optional files such as `debugfs.o` and `irq.o` change the symbols included in `soundwire-bus.o`; callers must use the stubs in headers where these features are disabled.
- AMD combines init and manager code into one module, but `amd_init.c` exports a namespace intended for outside AMD ACP users; namespace imports must match.
- A new file added to Kconfig but not to this Makefile would silently not build.

## Test and Build Signals
- `make M=drivers/soundwire` with relevant configs should confirm object composition.
- `CONFIG_DEBUG_FS=n` and `CONFIG_IRQ_DOMAIN=n` builds should verify that stubs satisfy call sites.
- `modinfo` should show platform modules corresponding to selected configs.
