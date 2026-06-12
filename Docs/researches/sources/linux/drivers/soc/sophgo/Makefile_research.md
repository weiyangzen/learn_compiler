# Research: sources/linux/drivers/soc/sophgo/Makefile

## Purpose
This Makefile connects Sophgo SoC Kconfig symbols to the object files built in this directory.

## Important APIs/data structures
It defines two kbuild object rules: `obj-$(CONFIG_SOPHGO_CV1800_RTCSYS) += cv1800-rtcsys.o` and `obj-$(CONFIG_SOPHGO_SG2044_TOPSYS) += sg2044-topsys.o`.

## Control flow
Kbuild expands each `obj-*` assignment according to the corresponding Kconfig value. `y` links the object built-in, `m` builds it as a module, and unset omits it.

## Dependencies
The file depends on symbols declared in `sources/linux/drivers/soc/sophgo/Kconfig` and on the matching C source files being present.

## Integration points
It is included by the parent SoC drivers build once the Sophgo directory is selected. Module names derive from object basenames.

## Risks
Object names must track source filenames and Kconfig symbols exactly. A mismatch would produce a silent missing driver or a kbuild error depending on configuration.

## Test/build signals
Run builds with both Sophgo symbols as built-ins and modules. Expected outputs are `cv1800-rtcsys.o`/`.ko` and `sg2044-topsys.o`/`.ko` when enabled, and no objects when disabled.
