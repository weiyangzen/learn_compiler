# Research: sources/linux/drivers/scsi/ibmvscsi/Makefile

## Purpose
This Makefile connects the IBM virtual SCSI drivers in the `ibmvscsi` directory to Kbuild. It selects the classic IBM virtual SCSI client driver and the IBM virtual Fibre Channel driver based on their Kconfig symbols.

## Important APIs/Data Structures
There are no runtime APIs or data structures in this file. The important build targets are `ibmvscsi.o` and `ibmvfc.o`.

`obj-$(CONFIG_SCSI_IBMVSCSI) += ibmvscsi.o` builds the IBM virtual SCSI object when `CONFIG_SCSI_IBMVSCSI` is enabled. `obj-$(CONFIG_SCSI_IBMVFC) += ibmvfc.o` builds the IBM virtual Fibre Channel object when `CONFIG_SCSI_IBMVFC` is enabled.

## Control Flow
There is no runtime control flow. Build-time control flow is entirely driven by Kbuild expansion of `obj-$(CONFIG_...)`. If a symbol is `y`, the object is linked into the built-in kernel object. If a symbol is `m`, the object is built as a module. If a symbol is unset, the object is omitted.

## Dependencies
This file depends on the Kconfig symbols `CONFIG_SCSI_IBMVSCSI` and `CONFIG_SCSI_IBMVFC`. It also depends on the corresponding source files in the same directory being able to produce `ibmvscsi.o` and `ibmvfc.o`.

The Makefile itself does not declare header, library, or subdirectory dependencies.

## Integration Points
The integration point is the Kbuild object list for the IBM virtual SCSI subdirectory. It links the SCSI subsystem configuration choices to the driver objects that implement those features.

The parent SCSI build must descend into this directory for these object declarations to matter. Once included by Kbuild, this file decides whether the IBM vSCSI and IBM vFC drivers participate in the kernel or module build.

## Risks
Because this Makefile only lists whole objects, any source split inside the drivers would require changing this file to use composite object variables. If implementation files are added without updating build rules, code can exist in the tree but never link into the driver.

Renaming either object or Kconfig symbol without updating this Makefile would silently disable the expected build target or cause a Kbuild failure.

The file has no per-feature conditionals beyond the two top-level symbols, so each selected object must compile for every configuration in which its Kconfig symbol can be enabled.

## Test/Build Signals
With `CONFIG_SCSI_IBMVSCSI=y`, Kbuild should include `ibmvscsi.o` in the built-in kernel objects. With `CONFIG_SCSI_IBMVSCSI=m`, it should produce an `ibmvscsi.ko` module.

With `CONFIG_SCSI_IBMVFC=y`, Kbuild should include `ibmvfc.o` in the built-in kernel objects. With `CONFIG_SCSI_IBMVFC=m`, it should produce an `ibmvfc.ko` module.

Unset symbols should omit the corresponding objects. Missing-object, unresolved-symbol, or unexpected-module-output failures indicate this Makefile or the matching Kconfig/source naming is out of sync.
