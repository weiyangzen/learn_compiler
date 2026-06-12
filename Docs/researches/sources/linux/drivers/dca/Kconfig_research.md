# Research: sources/linux/drivers/dca/Kconfig

## Purpose

This Kconfig file introduces the top-level `DCA` symbol for the Direct Cache Access service module. It is minimal, but it is the build-time gate that decides whether the DCA core and sysfs support are compiled at all.

## Important APIs/Data Structures

- The only substantive entity is the `config DCA` tristate symbol.
- Even though there are no runtime structures here, the symbol matters because `drivers/dca/Makefile` keys all object inclusion from it.

## Control Flow

Build-time control is simple: if `CONFIG_DCA` is enabled as built-in or module, kbuild includes the DCA service objects; otherwise the entire subsystem is absent.

## Dependencies

- Standard Kconfig tristate behavior; there are no explicit subordinate dependencies declared in this file.

## Integration Points

- Directly consumed by `drivers/dca/Makefile`.
- Indirectly controls whether DCA provider/client APIs from `dca-core.c` and sysfs support from `dca-sysfs.c` exist in the kernel.

## Risks

- Because the symbol has no explicit help text or dependencies here, configuration intent can be opaque unless the reader also checks the implementation files.

## Test/Build Signals

- Build signal: toggling `CONFIG_DCA` should add or remove the `dca.o` composite object from the build.
- Runtime signal: only kernels with `CONFIG_DCA` enabled should log DCA startup or expose the `dca` sysfs class.

