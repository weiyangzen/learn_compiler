# Research: sources/linux/drivers/media/dvb-frontends/drx39xyj/Makefile

## Purpose

`Makefile` wires the DRX39xyJ frontend driver into the kernel build. It defines the module object composition, ties it to `CONFIG_DVB_DRX39XYJ`, and adds the tuner include directory for compilation.

## Important APIs/Data Structures

`drx39xyj-objs := drxj.o` defines the linked object list for the module or built-in object. `obj-$(CONFIG_DVB_DRX39XYJ) += drx39xyj.o` gates compilation on the Kconfig symbol. `ccflags-y += -I$(srctree)/drivers/media/tuners/` adds tuner headers to the include path.

## Control Flow

The control flow is build-system driven: when `CONFIG_DVB_DRX39XYJ` is `y` or `m`, Kbuild builds `drxj.o` into `drx39xyj.o`; when disabled, no object is emitted for this directory entry.

## Dependencies

The file depends on Kbuild conventions and the Kconfig symbol from the sibling `Kconfig`. It also assumes `drxj.c` exists in the same directory and may include headers from `drivers/media/tuners/`.

## Integration Points

The produced `drx39xyj.o` provides the implementation behind public declarations in `drx39xxj.h` and the DRX driver headers. The extra include path integrates tuner-specific headers without requiring source files to use longer relative include paths.

## Risks

If `drxj.o` is renamed or split, this object list must change or the driver will silently fail at build time. The global `ccflags-y` include path can mask include-path assumptions by letting local source include tuner headers without explicit relative paths.

## Test/Build Signals

Build signals are direct: enabling `CONFIG_DVB_DRX39XYJ=m` should produce a `drx39xyj` module from `drxj.o`; enabling it built-in should link the object into the kernel; disabling it should omit this object while still allowing header stubs to compile.
