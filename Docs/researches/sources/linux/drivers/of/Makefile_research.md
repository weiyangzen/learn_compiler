# Research: sources/linux/drivers/of/Makefile

## Purpose
Maps Device Tree/Open Firmware Kconfig symbols to built objects in `drivers/of`.

## Important APIs/data structures
Always builds core objects `base.o`, `cpu.o`, `device.o`, `module.o`, `platform.o`, and `property.o`. Conditional objects include `address.o`, `irq.o`, `fdt.o`, `of_reserved_mem.o`, overlay, resolver, NUMA, KUnit, and unittest data.

## Control flow
Kbuild expands `obj-y` and `obj-$(CONFIG_...)` entries according to the active configuration. Nested `ifdef CONFIG_KEXEC_FILE` and `CONFIG_OF_FLATTREE` add `kexec.o` only when both are set.

## Dependencies
Depends on symbols defined in `drivers/of/Kconfig` and wider kernel Kconfig, including `CONFIG_KUNIT` and `CONFIG_KEXEC_FILE`.

## Integration points
Connects `CONFIG_OF_ADDRESS` to `address.o`, making the address translation APIs available to drivers that call OF resource helpers.

## Risks
Missing symbol selection can silently omit infrastructure objects. Unit test data is included only under `CONFIG_OF_UNITTEST`, so test builds must set the right symbols.

## Test/build signals
Build artifacts directly reflect enabled object lines; link errors for OF APIs usually indicate the relevant config object was omitted.
