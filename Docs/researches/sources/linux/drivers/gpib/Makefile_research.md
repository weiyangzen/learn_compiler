# Research: sources/linux/drivers/gpib/Makefile

## Purpose
- Wires the GPIB subsystem subdirectories into kbuild.
- Adds a common include path and maps each hardware/helper Kconfig symbol to its implementation directory.

## Important APIs/Data Structures
- `subdir-ccflags-y += -I$(src)/include` exposes shared GPIB headers to subdirectories.
- `obj-$(CONFIG_GPIB_*) += <dir>/` entries include adapter drivers, common core, and controller helpers.

## Control Flow
- kbuild descends into a subdirectory only when the corresponding config symbol is enabled.
- Runtime registration happens in the compiled driver modules.

## Dependencies
- Depends on `drivers/gpib/include` headers and Kconfig symbols.
- Assumes each subdirectory has a Makefile producing the expected module object.

## Integration Points
- Connects board drivers such as Agilent, CEC, CB7210, NI, HP, INES, and USB adapters to the GPIB build.
- Ensures all subtrees share the same include path for `gpibP.h` and related controller headers.

## Risks
- A missing directory mapping silently omits a driver from builds.
- Shared include flags mean header name conflicts or stale private headers can affect multiple drivers.

## Test/Build Signals
- Build coverage with representative GPIB symbols enabled should compile the selected subdirectories.
- Include-path failures or missing-object link errors point directly to this file or subdirectory Makefiles.
