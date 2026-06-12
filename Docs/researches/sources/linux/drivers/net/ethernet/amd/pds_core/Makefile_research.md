# Research: sources/linux/drivers/net/ethernet/amd/pds_core/Makefile

## Purpose
This Makefile defines the kernel build composition for the AMD/Pensando `pds_core` driver. It gates the module on `CONFIG_PDS_CORE` and links a single `pds_core.o` object from the driver lifecycle, devlink, auxiliary bus, device-command, admin queue, core queue, debugfs, and firmware-update implementation files.

## Important APIs/Data Structures
The file does not define C APIs or data structures. Its important build variables are `obj-$(CONFIG_PDS_CORE) := pds_core.o` and `pds_core-y`, which lists `main.o`, `devlink.o`, `auxbus.o`, `dev.o`, `adminq.o`, `core.o`, `debugfs.o`, and `fw.o`.

## Control Flow
Build flow is purely declarative. When `CONFIG_PDS_CORE` is enabled, kbuild emits `pds_core.o`; the module's runtime entry points are supplied by `main.o`, while the other object files satisfy the symbols declared in `core.h` and used by the driver.

## Dependencies
This Makefile depends on kernel kbuild conventions for composite objects. Runtime dependencies are implied by the object list: `main.o` needs the setup, teardown, devlink, adminq, auxbus, debugfs, and firmware helpers to be linked into the same module.

## Integration Points
It is the integration point between Kconfig selection and the C sources in `pds_core`. Adding or removing a C file from this driver requires updating `pds_core-y`; otherwise exported or internal symbols may fail to resolve during module link.

## Risks
The main risk is omission or ordering mismatch in the composite object list. Since the module is a single linked object, missing files can surface as unresolved symbols, while stale object entries can break builds after source moves.

## Test/Build Signals
The direct signal is a kernel build with `CONFIG_PDS_CORE=y` or `m`. Successful output should include a built `pds_core.o`/module with all listed objects linked. There is no standalone runtime test in the Makefile.
