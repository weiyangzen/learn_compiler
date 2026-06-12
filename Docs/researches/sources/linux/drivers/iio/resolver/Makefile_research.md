# Research: sources/linux/drivers/iio/resolver/Makefile

## Purpose
This Makefile maps resolver Kconfig symbols to the object files compiled into the kernel or modules.

## Important APIs/Data Structures
The key entries are `obj-$(CONFIG_AD2S90) += ad2s90.o`, `obj-$(CONFIG_AD2S1200) += ad2s1200.o`, and `obj-$(CONFIG_AD2S1210) += ad2s1210.o`. These are standard kbuild conditional object declarations.

## Control Flow
At build time, kbuild expands each `obj-$()` expression according to the resolved Kconfig value. A value of `y` builds the object into the built-in resolver directory object; a value of `m` builds a loadable module; an empty value omits it.

## Dependencies
Dependencies are supplied by `Kconfig`, not this Makefile. This file assumes source files with matching object names exist in the same directory.

## Integration Points
The Makefile is consumed by the parent IIO build. It is the build-side counterpart to `sources/linux/drivers/iio/resolver/Kconfig`, using the exact config symbols declared there.

## Risks
Symbol/object mismatches would silently omit intended drivers or fail builds. Because each object is single-file, any future split driver would need additional object aggregation rules rather than a direct one-object mapping.

## Test/Build Signals
Build checks are straightforward: selecting `CONFIG_AD2S90`, `CONFIG_AD2S1200`, or `CONFIG_AD2S1210` should compile the corresponding object. Module builds should produce `ad2s90.ko`, `ad2s1200.ko`, and `ad2s1210.ko`.
