# Research: sources/linux/drivers/scsi/esas2r/Makefile

## Purpose

`Makefile` defines how the ATTO ExpressSAS RAID adapter driver is built by Kbuild. It maps `CONFIG_SCSI_ESAS2R` to the composite object `esas2r.o` and lists the source object files that compose that driver.

## Important APIs/data structures

- `obj-$(CONFIG_SCSI_ESAS2R) += esas2r.o` conditionally adds the ESAS2R driver to the kernel build according to the Kconfig tristate.
- `esas2r-objs := ...` declares the composite object members:
  - `esas2r_log.o`
  - `esas2r_disc.o`
  - `esas2r_flash.o`
  - `esas2r_init.o`
  - `esas2r_int.o`
  - `esas2r_io.o`
  - `esas2r_ioctl.o`
  - `esas2r_targdb.o`
  - `esas2r_vda.o`
  - `esas2r_main.o`

## Control flow

Kbuild evaluates `CONFIG_SCSI_ESAS2R`. If the value is `y`, the listed members are linked into a built-in `esas2r.o`. If the value is `m`, the same composite object becomes the loadable module. If the value is unset or `n`, none of these ESAS2R objects are selected through this Makefile.

The member list establishes link participation for the driver's functional areas: logging, discovery, flash handling, initialization, interrupts, I/O, ioctl handling, target database, VDA support, and main driver registration.

## Dependencies

This Makefile depends on the `SCSI_ESAS2R` Kconfig symbol defined in the same directory. It also depends on the listed `.c` files existing in the ESAS2R directory and on their internal headers and symbol relationships compiling into one composite driver object.

There are no compiler flags, generated sources, conditional sub-objects, or per-file options declared here.

## Integration points

The Makefile is the bridge from Kconfig selection to compilation. It integrates the ESAS2R source files into the parent SCSI driver build and determines which source modules are part of the final driver.

The object list also signals functional ownership: ioctl ABI structures from `atioctl.h` are expected to be consumed by `esas2r_ioctl.o`, VDA structures by `esas2r_vda.o`, and hardware initialization/interrupt/I/O paths by the corresponding objects.

## Risks

Adding a new ESAS2R source file without updating `esas2r-objs` means it will not be linked. Removing or renaming a listed source file will break builds whenever `CONFIG_SCSI_ESAS2R` is enabled.

The fixed object list has no conditional feature split. Any optional code inside these objects must be controlled in C preprocessor logic or runtime paths rather than Kbuild selection.

Link order can matter for initcall-like section ordering or duplicate symbol diagnostics. Reordering should be treated as a build-system change, not just formatting.

## Test/build signals

The primary signal is a successful kernel or module build with `CONFIG_SCSI_ESAS2R=y` and `CONFIG_SCSI_ESAS2R=m`. The disabled state should not compile these objects.

Useful failure signals include missing object files, undefined symbols between ESAS2R components, duplicate symbols in the composite object, and module packaging output proving `esas2r.ko` is produced for modular builds.
