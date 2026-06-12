# Research: sources/linux/drivers/thunderbolt/Makefile

## Purpose
This Makefile defines the Thunderbolt/USB4 driver object composition and optional test object.

## Important APIs/Data Structures
The main aggregate object is `thunderbolt.o` controlled by `CONFIG_USB4`. It links many components including NHI, control channel, router/switch, cap, path, tunnel, eeprom, domain, DMA, icm, property, xdomain, LC, TMU, USB4, CLx, retimer, quirks, and optional debugfs/KUnit pieces. `thunderbolt_dma_test.o` is controlled by `CONFIG_USB4_DMA_TEST`.

## Control Flow
Kbuild aggregates `thunderbolt-objs` into `thunderbolt.o`. Optional objects are appended based on config symbols.

## Dependencies
It depends on Kconfig symbols in the Thunderbolt directory and the kernel Kbuild object list semantics.

## Integration Points
The listed source files provide shared symbols through the single driver object. The files in this work item, `acpi.o`, `cap.o`, and `clx.o`, are always part of the main `thunderbolt.o` when `CONFIG_USB4` is enabled.

## Risks
Adding a source file requires updating this list, or code will compile only if referenced elsewhere. Object ordering can matter for init/exit references and built-in link behavior.

## Test/Build Signals
Build signal is successful `CONFIG_USB4` compilation and optional debug/test object inclusion under their respective symbols.
