# Research: sources/linux/drivers/s390/scsi/Makefile

## Purpose
This Makefile defines how the S/390 zfcp Fibre Channel Protocol driver is built. It assembles the multi-object `zfcp.o` module or built-in object from its component source files when `CONFIG_ZFCP` is enabled.

## Important APIs/Data Structures
- `zfcp-objs` lists all object files that make up the composite zfcp driver.
- `obj-$(CONFIG_ZFCP) += zfcp.o` connects the composite object to the kernel Kbuild configuration.
- Listed components include auxiliary setup, CCW integration, debug features, ERP, Fibre Channel, FSF, QDIO, SCSI, sysfs, unit, and diagnostic objects.

## Control Flow
There is no runtime control flow. Kbuild expands `zfcp-objs` into the list of objects linked into `zfcp.o` and includes that target only when `CONFIG_ZFCP` evaluates to built-in or module.

## Dependencies
This file depends on Kbuild conventions for composite objects and on the `CONFIG_ZFCP` configuration symbol. The listed object names correspond to zfcp source files in the same directory.

## Integration Points
The Makefile is the build integration point for the zfcp driver. It determines that `zfcp_aux.o`, `zfcp_ccw.o`, and `zfcp_dbf.o` are linked with the rest of the zfcp implementation into one driver artifact.

## Risks
Omitting a required object from `zfcp-objs` causes unresolved symbols or missing runtime functionality. Adding an object without guarding its source dependencies can break builds for configurations where `CONFIG_ZFCP` is enabled. Object order can matter for initialization assumptions and symbol resolution diagnostics.

## Test/Build Signals
The primary signal is a successful kernel build with `CONFIG_ZFCP=y` or `CONFIG_ZFCP=m`. Link-time failures would indicate missing or misordered zfcp objects. A disabled `CONFIG_ZFCP` should result in no `zfcp.o` target being built.
