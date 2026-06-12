# Research: sources/linux/drivers/s390/cio/cio.h

## Purpose
Defines the core subchannel data structures and low-level CIO APIs shared across the s390 CIO subsystem. It is the central header for SCHIB/PMCW representation, subchannel state, configuration, and I/O instruction helper declarations.

## Important APIs/Data Structures
`struct pmcw` models the path-management control word. `struct schib_config` stores desired mutable SCHIB settings. `struct schib` combines PMCW, SCSW, measurement block address, and model data. `enum sch_todo` defines slow-path subchannel work. `struct subchannel` embeds the Linux device, SCHID, locks, type, path masks, SCHIB, SSD info, CSS driver pointer, pending todo, target config, and DMA mask. The header declares the low-level `cio_*` and transport-mode helper APIs.

## Control Flow
The header has no major executable flow except `to_subchannel()` and optional console stubs. Implementations in `cio.c`, `css.c`, `device.c`, and `chsc_sch.c` mutate the structures according to interrupts, machine checks, sysfs actions, and driver binding.

## Dependencies
Includes Linux mutex/device/mod_devicetable, s390 CHPID/CIO/FCX/SCHID/TPI headers, and local `chsc.h`. It depends on exact hardware layout packing for PMCW and SCHIB.

## Integration Points
All CSS drivers receive `struct subchannel` instances. `css.c` allocates and registers them, `cio.c` operates on their hardware state, `device.c` attaches ccw devices to I/O subchannels, and `chsc_sch.c` binds CHSC subchannels.

## Risks
Packed hardware structures are ABI-sensitive. The `subchannel` lock, registration mutex, and todo work fields require disciplined locking across interrupt and process contexts. Incorrect path masks or config cache updates can desynchronize software state from SCHIB hardware state.

## Test/Build Signals
Compile signals include successful use across all CIO files and s390 architecture headers. Runtime signals include stable subchannel device registration, valid sysfs attributes, correct interrupt dispatch, and no lockdep warnings around `subchannel.lock`.
