# Research: sources/linux/drivers/scsi/elx/Makefile

## Purpose
This Makefile builds the Emulex EFCT Fibre Channel target driver as one composite Kbuild object. It combines top-level EFCT driver files, transport/hardware/target implementation files, libefc Fibre Channel protocol files, and the SLI-4 support file.

## Important APIs/Data Structures
- `obj-$(CONFIG_SCSI_EFCT) := efct.o` declares the composite target.
- `efct-objs` first lists EFCT implementation objects such as `efct_driver.o`, `efct_io.o`, `efct_scsi.o`, `efct_xport.o`, `efct_hw.o`, `efct_hw_queues.o`, `efct_lio.o`, and `efct_unsol.o`.
- Additional `efct-objs` include `libefc/*` protocol/state-machine files and `libefc_sli/sli4.o`.

## Control Flow
There is no runtime control flow. Kbuild evaluates `CONFIG_SCSI_EFCT`; if selected, it compiles all listed objects and links them into the single `efct.o` built-in or module artifact.

## Dependencies
The file depends on the Kconfig symbol in `elx/Kconfig` and on the listed files under `efct/`, `libefc/`, and `libefc_sli/`. The source set assumes Linux PCI/SCSI/target/FC transport APIs are available through Kconfig dependencies.

## Integration Points
- Provides the build linkage that allows `efct_driver.c` to call into EFCT hardware, transport, SCSI target, and libefc helpers.
- Produces a single module name despite spanning multiple directories.
- Connects protocol library objects to the driver-specific function template configured in `efct_driver.c`.

## Risks
- Missing one subobject can produce link-time failures or disabled runtime behavior.
- Because `efct-objs` spans several internal subsystems, API changes in one area can break the whole composite module.
- The SPDX/copyright header is commented out, which is unusual style for active Kbuild files.

## Test/Build Signals
- `CONFIG_SCSI_EFCT=m` should produce an `efct.ko` module containing every listed object.
- Build logs should show objects from `efct`, `libefc`, and `libefc_sli`.
- Link success confirms that cross-file references such as hardware, transport, and libefc callbacks are satisfied.
