# Research: sources/linux/drivers/media/tuners/Makefile

## Purpose
Defines Kbuild object selection for common V4L/DVB tuner drivers. It maps each `CONFIG_MEDIA_TUNER_*` Kconfig symbol to the corresponding tuner object file.

## Important APIs/Data Structures
Important build variables are `ccflags-y`, `tda18271-objs`, and the `obj-$(CONFIG_MEDIA_TUNER_*)` assignments. The requested drivers map to `e4000.o`, `fc0011.o`, `fc0012.o`, `fc0013.o`, `fc2580.o`, `it913x.o`, `m88rs6000t.o`, `max2165.o`, and `mc44s803.o`.

## Control Flow
Kbuild evaluates each `obj-y`/`obj-m` assignment from the active configuration. If a tuner config is built-in or modular, its matching object is compiled and linked accordingly. Composite object `tda18271.o` is assembled from maps, common, and frontend pieces.

## Dependencies
Depends on Kconfig symbols defined in `Kconfig` and on Kbuild infrastructure. `ccflags-y` adds the DVB frontend include path for tuner sources that include frontend-private headers.

## Integration Points
This file is the build bridge between Kconfig selection and the C tuner implementations. The alphabetic ordering comment establishes maintenance expectations when new tuner symbols are added.

## Risks
If a Kconfig symbol is missing or misspelled in this Makefile, selected drivers will not build and attach functions may be unresolved or stubbed incorrectly. Object-order changes are usually low risk but violating the sorted convention makes future maintenance harder.

## Test/Build Signals
Signals include selected tuner objects appearing in build logs, generated modules such as `e4000.ko` or `fc0012.ko`, and no unresolved symbols for tuner attach/probe entry points.
