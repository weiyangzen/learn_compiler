# Research: sources/linux/drivers/scsi/libfc/Makefile

## Purpose
Defines how the Fibre Channel library object `libfc.o` is built when `CONFIG_LIBFC` is enabled.

## Important APIs/Data Structures
The build artifact is `libfc.o`. Its component objects are `fc_libfc.o`, `fc_disc.o`, `fc_exch.o`, `fc_elsct.o`, `fc_frame.o`, `fc_lport.o`, `fc_rport.o`, `fc_fcp.o`, and `fc_npiv.o`.

## Control Flow
Kbuild includes `libfc.o` conditionally through `obj-$(CONFIG_LIBFC)`. The `libfc-objs` variable orders all constituent objects linked into the library module or built-in object.

## Dependencies
Depends on the kernel Kbuild system and the `CONFIG_LIBFC` configuration symbol. The listed objects depend on SCSI, Fibre Channel transport headers, and libfc internals, but this Makefile itself only expresses the object composition.

## Integration Points
Low-level Fibre Channel drivers select or depend on `CONFIG_LIBFC` and link against the symbols provided by the combined `libfc.o`. This Makefile ensures discovery, exchange handling, ELS/CT helpers, frame handling, local/remote port logic, FCP, and NPIV support are linked together.

## Risks
Removing or misordering objects can produce unresolved symbols or missing runtime subsystems. Adding source files without updating `libfc-objs` would leave code unbuilt even if it compiles standalone.

## Test/Build Signals
Build with `CONFIG_LIBFC=y` and `CONFIG_LIBFC=m`. Verify `libfc.o` links, dependent low-level drivers resolve exported libfc symbols, and module packaging includes all listed object code.
