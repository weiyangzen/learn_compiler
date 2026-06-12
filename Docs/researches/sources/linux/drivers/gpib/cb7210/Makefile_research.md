# Research: sources/linux/drivers/gpib/cb7210/Makefile

## Purpose
- Builds the Measurement Computing/CB7210-compatible GPIB driver.
- Maps `CONFIG_GPIB_CB7210` to the `cb7210.o` object.

## Important APIs/Data Structures
- Uses `obj-$(CONFIG_GPIB_CB7210) += cb7210.o`.
- No runtime APIs are defined in this build file.

## Control Flow
- kbuild compiles `cb7210.c` only when the CB7210 driver is configured.
- Runtime registration happens in the module source.

## Dependencies
- Depends on Kconfig selecting GPIB common and NEC7210 support, plus bus-specific dependencies.
- Uses shared GPIB include paths from the parent Makefile.

## Integration Points
- Connects PCI, ISA, and PCMCIA CB7210-compatible board support to the GPIB build.
- Expected module output is `cb7210`.

## Risks
- Object mapping must be updated if the driver is split.
- Missing helper selection will appear as unresolved NEC7210/GPIB symbols.

## Test/Build Signals
- Enabling `CONFIG_GPIB_CB7210=m` should build `cb7210.ko`.
- Compile/link errors validate dependency or object-list issues.
