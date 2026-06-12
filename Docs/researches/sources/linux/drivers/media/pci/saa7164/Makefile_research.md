# Research: sources/linux/drivers/media/pci/saa7164/Makefile

## Purpose

This Makefile builds the SAA7164 PCIe bridge driver as one composite module from its board, core, firmware, bus, command, API, buffer, encoder, VBI, I2C, and DVB components. It also adds include paths for tuner and DVB frontend headers used by board-specific code.

## Important APIs and data structures

- `saa7164-objs := ...` lists all object files linked into the composite `saa7164.o`.
- `obj-$(CONFIG_VIDEO_SAA7164) += saa7164.o` ties the composite object to the Kconfig symbol.
- `ccflags-y` adds `drivers/media/tuners` and `drivers/media/dvb-frontends` include paths.

## Control flow

The kernel build system compiles each listed `saa7164-*.o` component and links them into the composite `saa7164.o` when `CONFIG_VIDEO_SAA7164` is enabled. The object list defines module composition but not runtime order; runtime ordering is determined by module init/probe paths in the component files.

## Dependencies

The Makefile depends on the sibling Kconfig setting and on headers from media tuner and DVB frontend directories. The object list assumes corresponding source files exist for core, I2C, DVB, firmware, bus, command, API, buffer, encoder, and VBI support.

## Integration points

This file integrates all SAA7164 implementation units into a single driver module. The researched files in this work item cover several listed components: cards, bus, command, API, and buffer.

## Risks

- Removing an object from `saa7164-objs` can leave unresolved symbols across the tightly coupled driver components.
- Include paths must stay aligned with board code that references frontend and tuner headers outside this directory.
- Because the driver is a composite module, partial builds of individual objects may not catch link-time integration issues.

## Test/build signals

Useful signals are successful `saa7164.o` composite linking, no missing tuner/frontend headers, and no unresolved symbols between API, bus, command, buffer, cards, core, I2C, DVB, encoder, firmware, and VBI objects.
