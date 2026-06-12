# Research: sources/linux/drivers/firmware/cirrus/Makefile

## Purpose
This Makefile wires Cirrus DSP firmware support into Kbuild and always descends into the local `test/` directory so that KUnit-related objects can be selected there.

## Important APIs/Data Structures
No runtime APIs or data structures are defined. The important build rules are:
- `obj-$(CONFIG_FW_CS_DSP) += cs_dsp.o`
- `obj-y += test/`

## Control Flow
Kbuild includes `cs_dsp.o` only when the core config symbol is enabled. It always visits the `test/` subdirectory, but the test subdirectory Makefile still controls whether utility or KUnit test objects are actually built.

## Dependencies
This Makefile depends on the config symbols defined in `sources/linux/drivers/firmware/cirrus/Kconfig` and on the nested Kbuild rules in `sources/linux/drivers/firmware/cirrus/test/Makefile`.

## Integration Points
The file integrates `cs_dsp.c` into the firmware driver build and delegates test-object selection to the `test` directory. The unconditional test descent lets KUnit symbols be resolved consistently when enabled.

## Risks
The Makefile is intentionally minimal. The main risk is adding new core or support files without updating the object lists. Because the test directory is always entered, its Makefile must stay dependency-clean for non-test builds.

## Test/Build Signals
With `CONFIG_FW_CS_DSP=y` or `m`, `cs_dsp.o` should compile. The `test/` directory should not add objects unless its Kconfig symbols are enabled. A normal non-KUnit build should be unaffected by the unconditional `obj-y += test/` descent.
